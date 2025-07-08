According to ChatGPT:

<html><head></head><body><p>Great question. <strong>App Translocation</strong> is one of macOS’s more obscure but critical security features, especially from <strong>macOS 10.12 Sierra onward</strong>, and continues to be relevant in <strong>macOS 15.2 (Sequoia)</strong>.</p>
<p>Here’s a detailed and updated explanation tailored for <strong>macOS 15.2+</strong>:</p>
<hr>
<h2>🔐 What is App Translocation?</h2>
<p><strong>App Translocation</strong> (a.k.a. <strong>Path Randomization</strong>) is a Gatekeeper security feature that <strong>protects users from malicious apps</strong> by launching downloaded apps from a <strong>read-only, randomized path</strong>—<strong>not from where the app was actually stored</strong>.</p>
<hr>
<h2>🕑 When Does App Translocation Happen? (macOS 15.2+)</h2>
<h3>✅ It is triggered <strong>only when all the following are true</strong>:</h3>
<ol>
<li>
<p>The <code inline="">.app</code> <strong>has a quarantine attribute</strong> (<code inline="">com.apple.quarantine</code>)</p>
</li>
<li>
<p>The app is <strong>not code-signed with a valid Apple certificate</strong></p>
</li>
<li>
<p>The user <strong>launches it by double-clicking</strong>, <strong>not</strong> from Terminal</p>
</li>
<li>
<p>The app bundle is located in a <strong>user-writable directory</strong>, e.g.:</p>
<ul>
<li>
<p><code inline="">~/Downloads</code></p>
</li>
<li>
<p>Desktop</p>
</li>
<li>
<p>Any non-root location</p>
</li>
</ul>
</li>
</ol>
<p>When these conditions are met, <strong>macOS translocates the app</strong> into a <strong>read-only temporary directory like</strong>:</p>
<pre><code>/private/var/folders/.../AppTranslocation/...
</code></pre>
<p>And launches it <strong>from there</strong>, <strong>without modifying the original app</strong>.</p>
<hr>
<h2>❗ Why Is This a Problem for Developers?</h2>
<h3>Because your app:</h3>
<ul>
<li>
<p><strong>Loses access to files via relative paths</strong></p>
</li>
<li>
<p>Can’t find bundled resources unless you use <code inline="">NSBundle</code> or <code inline="">NSBundle.main.resourcePath</code></p>
</li>
<li>
<p>May silently fail when loading helper binaries, tools, or dynamic libraries using <code inline="">../</code> paths</p>
</li>
<li>
<p>Appears to be launched from a <strong>different path</strong>, confusing logs and crash reports</p>
</li>
</ul>
<p>Example failure:</p>
<pre><code class="language-sh">OpenSpace_Helper not found at expected relative path
</code></pre>
<hr>
<h2>🛠️ How to Prevent App Translocation</h2>
<p>To avoid App Translocation on macOS 15.2+:</p>
<h3>✅ Remove the Quarantine Attribute</h3>
<p>If you're distributing unsigned apps:</p>
<pre><code class="language-bash">xattr -rd com.apple.quarantine /path/to/OpenSpace.app
</code></pre>
<p>This tells macOS: “The user trusts this app.” Now, it will launch from its actual path.</p>
<hr>
<h3>✅ OR: Sign the App Properly</h3>
<p>Even a <strong>self-signed</strong> or <strong>ad-hoc signed</strong> app (<code inline="">codesign --sign -</code>) is enough to stop App Translocation if:</p>
<ul>
<li>
<p>The signature covers all contents (<code inline="">--deep</code>)</p>
</li>
<li>
<p>The app is not marked as quarantined</p>
</li>
</ul>
<blockquote>
<p>Note: Only <strong>valid Developer ID-signed apps</strong> skip Gatekeeper <strong>and</strong> App Translocation.</p>
</blockquote>
<hr>
<h3>✅ OR: Launch the App from Terminal</h3>
<pre><code class="language-bash">open /path/to/OpenSpace.app
</code></pre>
<p>or</p>
<pre><code class="language-bash">./OpenSpace.app/Contents/MacOS/OpenSpace
</code></pre>
<p>Terminal-launched apps are <strong>not translocated</strong>, even if quarantined (though Gatekeeper may still block execution).</p>
<hr>
<h2>👀 How to Check If an App Was Translocated</h2>
<ol>
<li>
<p><strong>Log the current working path</strong> in your app:</p>
</li>
</ol>
<pre><code class="language-cpp">NSLog(@"Running from path: %@", [[NSBundle mainBundle] bundlePath]);
</code></pre>
<ol start="2">
<li>
<p>Or use <code inline="">Activity Monitor</code> → Select app → Right-click → “Open Files and Ports”</p>
</li>
</ol>
<p>If you see paths like:</p>
<pre><code>/private/var/folders/zz/zyxvpxvq6csfxvn_n00000sj0000gn/T/AppTranslocation/...
</code></pre>
<p>→ Your app was translocated.</p>
<hr>
<h2>🧠 TL;DR Summary</h2>

Condition | Result
-- | --
App is quarantined, unsigned, and double-clicked | ✅ Translocation happens
App is opened via Terminal | ❌ No Translocation
App is signed and valid | ❌ No Translocation
App has no quarantine attribute | ❌ No Translocation


<hr>
<p>Would you like a post-install script or GitHub workflow that strips quarantine from <code inline="">.app</code> files after building or downloading?</p></body></html>