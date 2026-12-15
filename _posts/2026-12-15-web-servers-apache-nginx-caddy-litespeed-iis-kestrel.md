---
layout: post
lang: en
title: "Twenty Years, Six Web Servers: Apache, NGINX, Caddy, LiteSpeed, IIS and Kestrel"
description: "From WAMP in 2006 to Kestrel behind NGINX on 1 GB VMs: how each web server entered my career, how they hold connections, what they cost in CPU and memory on the same box, their 2026 security record, and when I would pick each one."
date: 2026-12-15
categories: [Infrastructure, Coding]
subcategories:
  - "Infrastructure/Self-Hosting"
  - "Infrastructure/DevOps"
  - "Infrastructure/Cloud"
tags: [web-server, nginx, apache, caddy, litespeed, openlitespeed, iis, kestrel, reverse-proxy, performance, benchmark, security, dotnet, php, oci, self-hosting]
cover: /assets/img/posts/web-servers/cover.svg
image: /assets/img/posts/web-servers/cover.png
card_style: dark
---

<p class="lead">I have been putting web servers in front of code for twenty years. It started with Apache on a WAMP stack while I learned PHP, went through IIS for almost a decade of .NET Framework work, became NGINX at a bank that was building Pix, and today it is NGINX in front of Kestrel on four 1 GB virtual machines, with LiteSpeed quietly running the shared hosting next door. Caddy keeps coming up, so I finally measured it too. This post is that journey, plus the numbers: the same workload, on the same box, against five of the six servers.</p>

It is not a "which one is the fastest" post. Throughput matters less than people think once an application sits behind the server, and the benchmark section shows exactly why. It is a post about what each server is *for*, told through where I actually used it.

<div class="callout callout-tip">
  <div class="callout-label">The short version</div>
  <strong>NGINX</strong> is my default front door on Linux: TLS, static files and reverse proxy, in 6 MB of RAM. <strong>Kestrel</strong> is always the .NET application server, never the thing facing the internet on its own VM. <strong>LiteSpeed</strong> is what you get on cPanel hosting whether you notice or not. <strong>Apache</strong> remains the king of per-directory configuration. <strong>IIS</strong> is for .NET Framework on Windows. <strong>Caddy</strong> trades raw throughput for automatic HTTPS and a four-line config. On a single vCPU, putting any proxy in front of Kestrel costs far more than the choice between proxies.
</div>

<img src="{{ site.baseurl }}/assets/img/posts/web-servers/timeline.svg"
     alt="Timeline from 2006 to 2026 showing when each web server entered my work: Apache from 2006 to today, IIS at Inovação from 2011 and as a freelancer until 2021, NGINX from BS2 in 2019 to my OCI VMs today, LiteSpeed on the shared hosting, Kestrel for new .NET projects, and Caddy under evaluation in 2026"
     style="width:100%;max-width:860px;display:block;margin:1.75rem auto;border-radius:8px;border:1px solid var(--border);box-shadow:0 4px 20px rgba(26,23,20,.08);">

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">01</div>
  <div class="section-title-wrap"><h2>Apache: where everyone started</h2></div>
</div>

My first Apache was the one bundled in **WampServer**, around 2006/2007, when I started with PHP. Like most people of that generation, I did not choose Apache. It came in the box with PHP and MySQL, and `localhost` just worked.

The first time I actually *configured* it for something real was on a server at **PreLude**, the hosting company that is now **Nuvem Hospedagem**, and the use case is a good time capsule.

<div class="personal-story">
  <div class="personal-story-label">
    <i class="fas fa-user-circle"></i> My experience — a proxy before I knew the word
  </div>
  <p>MegaUpload premium download links were tied to the IP address that generated them while logged into a premium account. I built a small premium-link generator: my PHP code generated the link with my account, and Apache's <code>mod_proxy</code> streamed the file through my server, so friends could download using my premium access. If anyone opened the same link from their own IP, MegaUpload refused it. That was my first reverse proxy, years before I called it that.</p>
</div>

<img src="{{ site.baseurl }}/assets/img/posts/web-servers/megaupload-proxy.svg"
     alt="Diagram: friends' browsers request a file from my Apache server at PreLude; PHP generates a MegaUpload premium link with my account and mod_proxy streams the download from IP A, the only IP the link is valid for; the same link opened directly from a friend's IP is refused"
     style="width:100%;max-width:860px;display:block;margin:1.75rem auto;border-radius:8px;border:1px solid var(--border);box-shadow:0 4px 20px rgba(26,23,20,.08);">

That trick ended on 19/01/2012, when the US Department of Justice seized MegaUpload and shut it down. The pattern did not end there: one server holds the identity (an IP, a session, a certificate) and relays traffic on behalf of clients who don't have it. That is exactly what the Pix integration in section 03 looks like.

**What Apache is still best at** is configuration that lives next to the content. `.htaccess` lets every directory carry its own rewrites, auth and headers without touching the main config or reloading the server. That is why shared hosting was built on it, and why "Apache compatible" became a feature other servers advertise. The price is that Apache has to check for those files on every request, and its process-and-thread model uses more memory per connection than event-loop servers (section 07).

**Where I use it today:** almost nowhere directly. It survives only in the Docker images of a few PHP projects that were built exclusively for the shared hosting. I have already swapped most of those to NGINX, so my local environment matches what actually runs on my VMs.

**State in 2026:** the current release is **2.4.71**, published on 11/11/2026 to fix three CVEs, including a critical one in `mod_http2` (**CVE-2026-119618**, heap corruption and possible remote code execution, affecting 2.4.55 to 2.4.70). It was a heavy year. Version 2.4.67, in May, fixed a batch of flaws led by **CVE-2026-23918**, a double free in the HTTP/2 implementation with possible remote code execution (CVSS 8.8). HTTP/3 code was merged into Apache's development trunk in October, but it is not in any 2.4 release. Automatic certificates have existed since 2.4.30 through `mod_md`, which is still marked experimental.

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">02</div>
  <div class="section-title-wrap"><h2>IIS: almost a decade of .NET Framework</h2></div>
</div>

At **Inovação** (2011–2018, and as a freelancer until 2021) the stack was .NET Framework, so the web server was IIS. The applications were ASP.NET MVC and Web API. They ran on Windows Server 2012 (IIS 8) and later a newer Windows Server, both on a machine in the company's own server room and on a remote server at a hosting provider. <!-- TODO: confirm the second Windows Server version (2012 R2 = IIS 8.5, 2016 = IIS 10) and whether to name the hosting provider (Locaweb) -->

IIS works differently from everything else here. The first stop for a request is **HTTP.sys**, a Windows kernel-mode driver that accepts the connection, can serve cached responses without ever leaving the kernel, and queues requests for **worker processes** (`w3wp.exe`), one per *application pool*. The pool is IIS's unit of isolation: its own process, identity, .NET runtime version and recycling rules.

<div class="personal-story">
  <div class="personal-story-label">
    <i class="fas fa-user-circle"></i> My experience — the app pool that ran out of memory
  </div>
  <p>The pain I remember most is the application pool's worker process running out of memory.</p>
</div>

When `w3wp.exe` dies, every application in that pool goes down with it. IIS's built-in answer to slow leaks is **recycling**. By default an application pool recycles every **1,740 minutes (29 hours)**. IIS overlaps the old and new worker processes so there is usually no downtime, but anything in memory, like in-process session state, is lost. It is a safety net that can hide a leak for years. The fix is in the code; the recycle only buys time.

**State in 2026:** IIS is still **version 10.0**, the same major version since Windows Server 2016. It is patched through Windows Update rather than released on its own. HTTP/3 is available natively from Windows Server 2022. For modern .NET, IIS hosts ASP.NET Core applications through the **ASP.NET Core Module (ANCM)** in one of two ways. **In-process**, the app runs inside `w3wp.exe` on IIS's own server implementation (`IISHttpServer`), and Kestrel isn't involved. **Out-of-process**, IIS reverse-proxies to the app running on Kestrel in a separate process.

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">03</div>
  <div class="section-title-wrap"><h2>NGINX: the bank, then everything else</h2></div>
</div>

My first contact with NGINX in production was at **BS2** (2019–2021), during the build-up to Pix. Pix launched to the public on 16/11/2020, and banks talk to the Central Bank's instant payments system (SPI) through **ICOM**, the SPI's communication interface. Access to ICOM only happens over the **RSFN**, the private network of the Brazilian financial system, with certificates and an IP allow-list.

Our side had an in-house service, also called *icom* internally, that sat at the edge and translated between what came from the RSFN and the bank's internal systems. NGINX was the **load balancer in front of it**. All of this ran on physical servers in the bank's own (colocated) data center. For this path we were not using PaaS or IaaS yet.

<img src="{{ site.baseurl }}/assets/img/posts/web-servers/bs2-icom-load-balancer.svg"
     alt="Diagram of the BS2 setup: internal bank systems call NGINX, which load-balances across several instances of the in-house icom service; the icom service translates between the internal side and the RSFN, which connects to the Central Bank's ICOM interface for the SPI instant payments system; all inside the bank's colocated data center"
     style="width:100%;max-width:860px;display:block;margin:1.75rem auto;border-radius:8px;border:1px solid var(--border);box-shadow:0 4px 20px rgba(26,23,20,.08);">

That infrastructure, NGINX included, was owned by the bank's architect. In a load-balancer role NGINX needs very little: an `upstream` block listing the backend servers and a `proxy_pass` to it.

<!-- TODO: NGINX war story (a 502 at 3 a.m., a proxy_pass trailing slash, an expired certificate…) — uncomment when written
<div class="personal-story">
  <div class="personal-story-label">
    <i class="fas fa-user-circle"></i> My experience — when NGINX bit me
  </div>
  <p>…</p>
</div>
-->

**Why it runs on all my VMs today.** When I set up my four OCI free-tier machines (1 vCPU, 1 GB each, described in [18 services on 4 VMs of 1 GB]({{ site.baseurl }}/artigos/18-servicos-4-vms-1gb-free-tier/) and [A Map of My Infrastructure]({{ site.baseurl }}/artigos/my-infrastructure/)), the choice was easy: it is lighter and simpler, I already knew how to use it, and it had every feature I needed. On those machines NGINX terminates TLS on port 443 and reverse-proxies to the .NET services on localhost. I used to run **NGINX UI** on top of it and removed it from all hosts in July 2026. I wasn't using it anymore, and it was one more process running for almost no practical benefit. A web UI with control over your web server is also one more thing to patch.

**State in 2026:** the stable branch is **1.30.9** and mainline is **1.31.11**, both released on 09/12/2026 with six more CVE fixes. Branches 1.28 and 1.29 are already end-of-life. It has been a rough year: by mid-October nginx.org already listed **26 vulnerabilities from 2026**, against 2 in 2025 and 7 in 2024, and security releases kept coming in November and December. The October batch included a buffer overflow with `alias` + `rewrite` and a use-after-free with SSI + AIO. One worth knowing is the `rewrite` module overflow fixed in May (CVE-2026-42945), which was exploited within days of disclosure. Since August 2025, NGINX also has native ACME (automatic certificates) through `ngx_http_acme_module`, written in Rust, which supports only HTTP-01 challenges for now.

<div class="callout callout-warn">
  <div class="callout-label">Distro packages lag — check what you actually run</div>
  Ubuntu 24.04 ships NGINX 1.24 and Apache 2.4.58, the versions in my benchmark. Upstream, those branches are long dead; Ubuntu backports security fixes into them instead. That is fine as long as you track the distribution's security updates (unattended-upgrades) and don't compare <code>nginx -v</code> to nginx.org's advisory list. If you need upstream features like HTTP/3 or the ACME module, use nginx.org's own repository.
</div>

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">04</div>
  <div class="section-title-wrap"><h2>LiteSpeed: the server I was using without choosing it</h2></div>
</div>

My shared hosting at Nuvem Hospedagem (the server I call *osasco*) runs cPanel, and cPanel reports **Apache 2.4.68**. But this is what the sites actually answer:

```bash
$ curl -sI https://zerocool.com.br/ | grep -iE "^(HTTP|server|x-powered|alt-svc)"
HTTP/2 301
x-powered-by: PHP/8.3.36
server: LiteSpeed
alt-svc: h3=":443"; ma=2592000, h3-29=":443"; ma=2592000
```

**LiteSpeed Enterprise** is a commercial, event-driven server designed as a **drop-in replacement for Apache**. It reads `httpd.conf` and `.htaccess` directly and supports `mod_rewrite` and `mod_security` rules, so a host can swap the engine underneath cPanel without customers changing anything. The `alt-svc` header shows it is also serving **HTTP/3**, which Apache 2.4 cannot do.

<div class="personal-story">
  <div class="personal-story-label">
    <i class="fas fa-user-circle"></i> My experience — noticed, never questioned
  </div>
  <p>I noticed the <code>server: LiteSpeed</code> header a long time ago and never worried about it, because my <code>.htaccess</code> files kept working exactly the same. I never measured or compared the difference. In a way, that is the best compliment a drop-in replacement can get.</p>
</div>

There are two products with the same name:

- **LiteSpeed Enterprise** is licensed and the one that integrates with cPanel. There is a free *Starter* licence limited to one domain, one worker and 2 GB of RAM.
- **OpenLiteSpeed** is the GPLv3 open-source sibling. It shares the engine but has its own configuration format and WebAdmin console. It understands rewrite rules from `.htaccess`, but changes need a restart, and it does not run under cPanel. It is what I benchmarked.

**State in 2026:** the cPanel ecosystem disclosed a critical **privilege escalation** in LiteSpeed Enterprise versions before 6.3.7 in September, and an HTTP/3 fix followed, so anything on 6.3.x should be on 6.3.7 build 8 (03/11/2026) or later. On shared hosting this is the host's job, which is both the advantage and the risk of not owning the server. OpenLiteSpeed is at **1.9.4**.

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">05</div>
  <div class="section-title-wrap"><h2>Kestrel: the server that ships inside your app</h2></div>
</div>

Kestrel is different in kind. It isn't a product you install. It is ASP.NET Core's default, cross-platform HTTP server, so "running Kestrel" usually means running your own process. The exceptions are IIS in-process hosting and the Windows-only HTTP.sys server. It is very fast for dynamic content, and in the benchmark below it answers a minimal API endpoint at almost 80,000 requests per second on one core. What it doesn't do is anything outside the application: no virtual hosts, no certificate automation, no `.htaccess`, no serving five sites from one config.

That is why I always put something in front of it:

- **On my VMs**, Kestrel listens on `127.0.0.1` and NGINX sits in front, mainly because of TLS. Certificates, renewals, HTTP→HTTPS redirects and headers live in one place for every service on the box. The deploy itself is in [Deploying a C# .NET 10 app to an Ubuntu VPS with NGINX]({{ site.baseurl }}/artigos/deploy-csharp-dotnet10-vps-nginx-load-balancing-rolling-deploy/).
- **At my current employer**, the applications run on **Azure Container Apps** from a Docker image. There, the platform's ingress is an **Envoy** edge proxy that terminates TLS and routes to the container. The container's Kestrel speaks plain HTTP. Same pattern, but someone else owns the proxy.

<img src="{{ site.baseurl }}/assets/img/posts/web-servers/how-i-run-it-today.svg"
     alt="Three setups side by side. OCI vinhedo VMs: Internet to NGINX for TLS on 443, then Kestrel on localhost. Shared hosting osasco: Internet to LiteSpeed Enterprise acting as Apache with HTTP/2 and HTTP/3, then PHP 8.3. Work on Azure Container Apps: Internet to the platform's Envoy edge proxy for TLS, then Kestrel in the container"
     style="width:100%;max-width:860px;display:block;margin:1.75rem auto;border-radius:8px;border:1px solid var(--border);box-shadow:0 4px 20px rgba(26,23,20,.08);">

<div class="callout callout-warn">
  <div class="callout-label">CVE-2025-55315 — the 9.9 that a proxy doesn't automatically fix</div>
  In October 2025 Microsoft patched an <strong>HTTP request smuggling</strong> flaw in Kestrel with a CVSS score of 9.9, the highest ever assigned to ASP.NET Core. The bug was in how Kestrel parsed chunk extensions in chunked requests. When a proxy and Kestrel disagree about where one request ends, an attacker can hide a second request inside the first. That second request reaches the app without passing the proxy's checks, for example an authenticated endpoint behind an unauthenticated one. The score reflects that worst case, not the parser bug alone. Having NGINX in front does not make you immune, because smuggling exploits exactly the gap between two parsers. The fix is to patch: .NET 8.0.21, 9.0.10 and every .NET 10 release include it.
</div>

**State in 2026:** **.NET 10** is the LTS release, supported until November 2028. **.NET 11** shipped on 10/11/2026 as a Standard Term Support release, now 24 months. The same day, **.NET 8 and .NET 9 both reached end of support**, so anything still on them no longer receives security fixes. Kestrel supports HTTP/3, but on Linux it needs the `libmsquic` package, which the stock container images don't include.

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">06</div>
  <div class="section-title-wrap"><h2>Caddy: the one that keeps getting recommended</h2></div>
</div>

Caddy entered this story in an unusual way. Claude suggested it in more than one conversation about my setup. I had heard of it but never looked further. Its pitch is clear: written in Go, first released in 2015, and billed as the first web server to serve sites over HTTPS **automatically and by default**. You name a domain and Caddy obtains and renews the certificate. A complete reverse-proxy config fits in a few lines:

```caddyfile
api.example.com {
    reverse_proxy 127.0.0.1:5000
}
```

The NGINX equivalent needs a `server` block, certificate paths and a certbot timer. Caddy also enables HTTP/3 by default, and Go gives it memory safety that C servers can't promise.

The cost shows up in the benchmark. On one core, Caddy was the slowest server in every scenario, and I checked it wasn't my harness: the process was pinned at **100% CPU**. For my use (proxying to .NET APIs) that gap matters less, but it doesn't disappear. Caddy still did 38% fewer requests per second than NGINX through the same proxy path.

**State in 2026:** current version **2.11.9** (05/11/2026), a security-focused follow-up mostly hardening FastCGI. In February, 2.11.1 fixed a batch of CVEs. The most serious, **CVE-2026-27590** (NVD 9.8), could make the FastCGI transport run non-`.php` files as PHP when attackers control file contents, such as with uploads.

My decision for now: **I'm staying with NGINX.** On my VMs Caddy would only be a reverse proxy, and NGINX already does that, uses less of the one core I have, and is the server I already know.

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">07</div>
  <div class="section-title-wrap"><h2>How each one holds a connection</h2></div>
</div>

Most of the differences in the next section come from architecture, not from code quality.

<img src="{{ site.baseurl }}/assets/img/posts/web-servers/connection-models.svg"
     alt="Five process models side by side: Apache event MPM with a parent process, child processes, listener threads and worker threads; NGINX and OpenLiteSpeed with a master and one event-loop worker per core; Caddy as one Go process with a goroutine per connection; IIS with the HTTP.sys kernel driver queuing requests for w3wp.exe per application pool; Kestrel as socket transport and thread pool inside the .NET application"
     style="width:100%;max-width:860px;display:block;margin:1.75rem auto;border-radius:8px;border:1px solid var(--border);box-shadow:0 4px 20px rgba(26,23,20,.08);">

- **Event loops (NGINX, OpenLiteSpeed, LiteSpeed)** keep thousands of sockets per worker and never dedicate a thread to a connection. That is why they lead on static files and use so little memory.
- **Apache's event MPM** is a hybrid: a listener thread parks idle keep-alive connections, but each active request still occupies a worker thread. It's flexible, with modules and `.htaccess` in-process, and heavier.
- **Caddy** relies on Go's runtime: a goroutine per connection over the netpoller. That makes it simple and safe, but every request pays for the runtime and garbage collector.
- **IIS** pushes the first hop into the Windows kernel and isolates applications in pools, which is great for multi-tenant Windows servers and irrelevant on Linux.
- **Kestrel** is your application. Its speed on dynamic responses comes from skipping the hop entirely.

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">08</div>
  <div class="section-title-wrap"><h2>The benchmark: same box, same load</h2></div>
</div>

IIS is out of the measurements, since it needs Windows. The other five ran on the same Linux machine:

- **Hardware:** a 2-vCPU cloud sandbox, with the server (and Kestrel) pinned to CPU 0 and the load generator `wrk` pinned to CPU 1. One core for the server is the same budget as my OCI free-tier VMs.
- **Load:** `wrk -t1 -c100`, three runs of 15 seconds per scenario, keeping the median after a 3-second warm-up.
- **Settings:** access logs off, compression off, one worker, otherwise defaults.
- **Versions:** NGINX 1.24.0 and Apache 2.4.58 (event MPM) from Ubuntu 24.04, Caddy 2.11.7, OpenLiteSpeed 1.9.4 and Kestrel on .NET 10.
- **Scenarios:** a 1 KB static file (per-request overhead), a 100 KB static file (throughput), and a **reverse proxy** to a minimal Kestrel endpoint on the same core. That last one is the shape of every service on my VMs.

<img src="{{ site.baseurl }}/assets/img/posts/web-servers/benchmark-results.svg"
     alt="Benchmark chart. Static 1 KB requests per second: OpenLiteSpeed 104,971, NGINX 96,412, Kestrel 45,630, Apache 33,321, Caddy 12,215. Static 100 KB: NGINX 49,566, OpenLiteSpeed 43,864, Apache 32,933, Kestrel 12,687, Caddy 6,735. Reverse proxy to Kestrel on the same core: OpenLiteSpeed 13,783, NGINX 11,908, Apache 10,215, Caddy 7,382, while Kestrel alone answers 79,719. Idle memory: NGINX 6.2 MB, Apache 14.1, OpenLiteSpeed 19.3, Caddy 42.1, Kestrel 52.9"
     style="width:100%;max-width:860px;display:block;margin:1.75rem auto;border-radius:8px;border:1px solid var(--border);box-shadow:0 4px 20px rgba(26,23,20,.08);">

<table class="compare-table">
  <thead><tr><th>Server</th><th>1 KB req/s</th><th>100 KB req/s</th><th>Proxy → Kestrel req/s</th><th>Proxy p99</th><th>RAM idle → load</th></tr></thead>
  <tbody>
    <tr><td>NGINX 1.24</td><td>96,412</td><td><strong>49,566</strong></td><td>11,908</td><td>24.1 ms</td><td><strong>6.2 → 7.7 MB</strong></td></tr>
    <tr><td>Apache 2.4.58</td><td>33,321</td><td>32,933</td><td>10,215</td><td>40.4 ms</td><td>14.1 → 35.1 MB</td></tr>
    <tr><td>Caddy 2.11.7</td><td>12,215</td><td>6,735</td><td>7,382</td><td>33.5 ms</td><td>42.1 → 64.0 MB</td></tr>
    <tr><td>OpenLiteSpeed 1.9.4</td><td><strong>104,971</strong></td><td>43,864</td><td><strong>13,783</strong></td><td>24.5 ms</td><td>19.3 → 22.4 MB</td></tr>
    <tr><td>Kestrel (.NET 10)</td><td>45,630</td><td>12,687</td><td>79,719 <em>(direct)</em></td><td>2.8 ms</td><td>52.9 → 219.6 MB</td></tr>
  </tbody>
</table>

What the numbers say:

1. **Static files are an event-loop game.** OpenLiteSpeed and NGINX are in a class of their own, at roughly 3× Apache and 8× Caddy for small files. OpenLiteSpeed's edge on 1 KB likely comes from its in-memory cache for small static files; NGINX edges ahead on 100 KB. OpenLiteSpeed also had by far the steadiest tail on large files (p99 4.4 ms against NGINX's 40.9 ms).
2. **On one core, the proxy hop is the bill.** Kestrel alone answers `/api/hello` at ~80k req/s. Put *any* server in front of it on the same core and you get 7k–14k. The proxy and the application now share the CPU, and every request is parsed twice and crosses the loopback twice. On a 1-vCPU VM, the difference between NGINX and Apache (17%) is small next to the difference between proxy and no proxy (85%). That is the real trade-off I accepted in exchange for TLS in one place.
3. **Memory follows the architecture.** NGINX idles at 6 MB. Kestrel's 220 MB under load is mostly the .NET server garbage collector sizing its heap for throughput, which you can tune down (workstation GC, `GCHeapHardLimit`) on 1 GB machines.
4. **Caddy is CPU-bound, not broken.** Its process sat at 100% of its core. For a side project that serves a few requests per second, the gap is invisible. At the limit it is real.

<div class="callout callout-tip">
  <div class="callout-label">Read this as relative, not absolute</div>
  These numbers come from a cloud sandbox with plain HTTP on loopback: no TLS, no real network, no application logic. They measure each server's overhead and how they compare to each other. They don't predict what your site can serve. TLS handshakes, real latency and a database will dominate long before any of these limits.
</div>

<!-- TODO: add the numbers from the vinhedo VMs (x86 E2.1.Micro and Ampere A1) once the wsbench kit has run there, plus the link to the kit
<div class="section-header">
  <div class="section-num">08b</div>
  <div class="section-title-wrap"><h2>On real 1 GB VMs: AMD vs Ampere</h2></div>
</div>
-->

<div class="divider">· · ·</div>

<div class="section-header">
  <div class="section-num">09</div>
  <div class="section-title-wrap"><h2>Side by side</h2></div>
</div>

<table class="compare-table">
  <thead><tr><th></th><th>Apache</th><th>NGINX</th><th>Caddy</th><th>LiteSpeed</th><th>IIS</th><th>Kestrel</th></tr></thead>
  <tbody>
    <tr><td>Latest (15/12/2026)</td><td>2.4.71</td><td>1.30.9 / 1.31.11</td><td>2.11.9</td><td>Ent. 6.3.7+ · OLS 1.9.4 (tested)</td><td>10.0</td><td>.NET 10 LTS / 11</td></tr>
    <tr><td>Cost</td><td>Free</td><td>Free (Plus is paid)</td><td>Free</td><td>Ent. paid (free Starter) · OLS free</td><td>With Windows Server</td><td>Free (with .NET)</td></tr>
    <tr><td>Runs on Linux</td><td><span class="check">✓</span></td><td><span class="check">✓</span></td><td><span class="check">✓</span></td><td><span class="check">✓</span></td><td><span class="cross">✗</span></td><td><span class="check">✓</span></td></tr>
    <tr><td>Runs on Windows</td><td><span class="check">✓</span></td><td><span class="partial">~</span></td><td><span class="check">✓</span></td><td><span class="cross">✗</span></td><td><span class="check">✓</span></td><td><span class="check">✓</span></td></tr>
    <tr><td><code>.htaccess</code></td><td><span class="check">✓</span></td><td><span class="cross">✗</span></td><td><span class="cross">✗</span></td><td><span class="check">✓</span> Ent. · <span class="partial">~</span> OLS</td><td><span class="cross">✗</span> (web.config)</td><td><span class="cross">✗</span></td></tr>
    <tr><td>Built-in ACME / auto HTTPS</td><td><span class="partial">~</span> mod_md</td><td><span class="partial">~</span> acme module</td><td><span class="check">✓</span> default</td><td><span class="partial">~</span> via panel</td><td><span class="cross">✗</span></td><td><span class="cross">✗</span></td></tr>
    <tr><td>HTTP/3</td><td><span class="cross">✗</span> (trunk only)</td><td><span class="check">✓</span></td><td><span class="check">✓</span> default</td><td><span class="check">✓</span></td><td><span class="check">✓</span> Server 2022+</td><td><span class="check">✓</span> needs libmsquic</td></tr>
    <tr><td>Reverse proxy / LB</td><td><span class="check">✓</span></td><td><span class="check">✓</span></td><td><span class="check">✓</span></td><td><span class="check">✓</span></td><td><span class="partial">~</span> ARR</td><td><span class="cross">✗</span> (YARP library)</td></tr>
    <tr><td>Memory-safe language</td><td><span class="cross">✗</span> C</td><td><span class="cross">✗</span> C</td><td><span class="check">✓</span> Go</td><td><span class="cross">✗</span></td><td><span class="cross">✗</span></td><td><span class="check">✓</span> C#</td></tr>
    <tr><td>Notable 2026–25 security</td><td>CVE-2026-119618 (critical)</td><td>26+ CVEs in 2026</td><td>CVE-2026-27590 (9.8)</td><td>Ent. priv. escalation &lt; 6.3.7</td><td>Monthly Windows patches</td><td>CVE-2025-55315 (9.9)</td></tr>
  </tbody>
</table>

For context on popularity, W3Techs' survey on 12/11/2026 had Cloudflare's edge at 33.7% of websites, NGINX at 30.0%, Apache at 20.9%, LiteSpeed at 13.5%, IIS at 2.9%, Caddy at 1.2% and Kestrel at 0.1%. Kestrel's number is misleading by design: almost every Kestrel on the internet hides behind something else that answers the `Server` header.

<div class="conclusion">
  <h2>What I use, and when I'd use each</h2>
  <p><strong>What I run today:</strong> NGINX in front of Kestrel on every VM, LiteSpeed (chosen by my host) on the shared hosting, and Envoy in front of Kestrel at work. The common rule across all three: <em>a dedicated, battle-tested server terminates TLS and faces the internet; the application server only speaks plain HTTP on a private interface.</em></p>
  <p><strong>NGINX</strong> — the default front door for Linux VMs: TLS, static files, reverse proxy and load balancing in a few megabytes. Use the distribution's security updates or nginx.org's repo, and patch quickly; 2026 showed that "boring and stable" still needs maintenance.</p>
  <p><strong>Apache</strong> — when per-directory configuration matters: many tenants editing their own <code>.htaccess</code>, legacy <code>mod_php</code> apps, or a team that knows it deeply. For new projects I don't reach for it anymore.</p>
  <p><strong>LiteSpeed</strong> — if you are on cPanel shared hosting, you probably already have it, and that's good news. OpenLiteSpeed is worth a look for a WordPress VPS with LSCache. Its static-file numbers were the best I measured.</p>
  <p><strong>Caddy</strong> — small setups, internal tools and side projects where automatic HTTPS and a four-line config are worth more than raw throughput. Excellent defaults; not my pick while NGINX is already wired into everything I run.</p>
  <p><strong>IIS</strong> — .NET Framework applications, Windows authentication, or an organisation that is all-in on Windows Server. For modern .NET on Linux there is no reason to choose it.</p>
  <p><strong>Kestrel</strong> — the default whenever you write ASP.NET Core outside IIS; it effectively <em>is</em> your app. Expose it directly only when a platform already terminates TLS in front of it (Container Apps, App Service, a Kubernetes ingress). Otherwise put NGINX, Caddy or YARP in front, and keep the runtime patched, because a proxy won't save you from a parser bug.</p>
</div>

<div class="references">
  <p class="references-title">References</p>
  <ol class="references-list">
    <li>W3Techs. <strong>Usage statistics of web servers.</strong> <a href="https://w3techs.com/technologies/overview/web_server" target="_blank">w3techs.com</a></li>
    <li>HeroDevs. <strong>NGINX Versions, EOL Dates, and Latest Releases (October 2026).</strong> <a href="https://www.herodevs.com/blog-posts/nginx-versions-eol-dates-and-latest-releases-october-2026" target="_blank">herodevs.com</a></li>
    <li>webhosting.today. <strong>nginx has disclosed 26 vulnerabilities in 2026; the latest five are fixed in 1.30.6 and 1.31.7.</strong> <a href="https://webhosting.today/2026/10/16/nginx-has-disclosed-26-vulnerabilities-in-2026-the-latest-five-are-fixed-in-1-30-6-and-1-31-7/" target="_blank">webhosting.today</a></li>
    <li>nginx.org. <strong>nginx news (2026).</strong> <a href="https://nginx.org/2026.html" target="_blank">nginx.org</a></li>
    <li>The Hacker News. <strong>NGINX fixes 5 flaws.</strong> <a href="https://thehackernews.com/2026/10/nginx-fixes-5-flaws-including-possible.html" target="_blank">thehackernews.com</a></li>
    <li>NGINX. <strong>NGINX Introduces Native Support for ACME Protocol.</strong> <a href="https://blog.nginx.org/blog/native-support-for-acme-protocol" target="_blank">blog.nginx.org</a></li>
    <li>Apache. <strong>Apache HTTP Server 2.4 vulnerabilities.</strong> <a href="https://httpd.apache.org/security/vulnerabilities_24.html" target="_blank">httpd.apache.org</a></li>
    <li>heise online. <strong>Apache HTTP Server: Highly critical flaws allow malicious code injection (2.4.67).</strong> <a href="https://heise.de/-11284235" target="_blank">heise.de</a></li>
    <li>Apache. <strong>mod_md — certificate provisioning via ACME.</strong> <a href="https://httpd.apache.org/docs/2.4/mod/mod_md.html" target="_blank">httpd.apache.org</a></li>
    <li>Caddy. <strong>Release v2.11.9.</strong> <a href="https://github.com/caddyserver/caddy/releases" target="_blank">github.com</a></li>
    <li>NVD. <strong>CVE-2026-27590 (Caddy FastCGI path split).</strong> <a href="https://nvd.nist.gov/vuln/detail/cve-2026-27590" target="_blank">nvd.nist.gov</a></li>
    <li>cPanel. <strong>How to install LiteSpeed Web Server and LiteSpeed Cache on cPanel.</strong> <a href="https://cpanel.net/blog/products/how-to-install-litespeed-web-server-and-litespeed-cache-on-cpanel/" target="_blank">cpanel.net</a></li>
    <li>aicybr. <strong>LiteSpeed Enterprise 6.3.7 privilege escalation.</strong> <a href="https://aicybr.com/blog/litespeed-enterprise-6-3-7-privilege-escalation" target="_blank">aicybr.com</a></li>
    <li>webhosting.today. <strong>LiteSpeed patches critical HTTP/3 flaw.</strong> <a href="https://webhosting.today/2026/11/05/litespeed-patches-critical-http-3-flaw-ahead-of-november-16-disclosure/" target="_blank">webhosting.today</a></li>
    <li>Scott Forsyth. <strong>Why is the IIS default app pool recycle set to 1740 minutes?</strong> <a href="https://weblogs.asp.net/owscott/why-is-the-iis-default-app-pool-recycle-set-to-1740-minutes/" target="_blank">weblogs.asp.net</a></li>
    <li>saotn. <strong>How to enable HTTP/3 in Windows Server 2022.</strong> <a href="https://www.saotn.org/windows-server/how-to-enable-http-3-in-windows-server-2022/" target="_blank">saotn.org</a></li>
    <li>The Register. <strong>Microsoft kills 9.9-rated ASP.NET Core bug — "our highest ever" score.</strong> <a href="https://www.theregister.com/2025/10/16/microsoft_aspnet_core_vulnerability/" target="_blank">theregister.com</a></li>
    <li>Microsoft. <strong>.NET 8 and .NET 9 will reach End of Support on November 10, 2026.</strong> <a href="https://devblogs.microsoft.com/dotnet/dotnet-8-9-end-of-support/" target="_blank">devblogs.microsoft.com</a></li>
    <li>Microsoft Learn. <strong>Use HTTP/3 with the ASP.NET Core Kestrel web server.</strong> <a href="https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/http3" target="_blank">learn.microsoft.com</a></li>
    <li>Microsoft Learn. <strong>Networking in Azure Container Apps — HTTP edge proxy behavior.</strong> <a href="https://learn.microsoft.com/azure/container-apps/networking" target="_blank">learn.microsoft.com</a></li>
    <li>Banco Central do Brasil. <strong>Manual das Interfaces de Comunicação (ICOM / DICT).</strong> <a href="https://www.bcb.gov.br/estabilidadefinanceira/comunicacaodados" target="_blank">bcb.gov.br</a></li>
    <li>Wikipedia. <strong>Seizure of Megaupload.</strong> <a href="https://en.wikipedia.org/wiki/Seizure_of_Megaupload" target="_blank">wikipedia.org</a></li>
    <li>Hosting Advice. <strong>Caddy's automatic HTTPS implementation.</strong> <a href="https://www.hostingadvice.com/blog/caddy-automatic-https-implementation-reinvents-web-servers/" target="_blank">hostingadvice.com</a></li>
  </ol>
</div>
