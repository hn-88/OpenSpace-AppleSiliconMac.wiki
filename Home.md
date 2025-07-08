Welcome to the OpenSpace-AppleSiliconMac wiki!

## Troubleshooting "OpenSpace.app not opening"

Chatgpt advises the following:

<html><head></head><body><p>Yes, you <strong>can run a self-compiled <code inline="">OpenSpace.app</code> from the terminal</strong>, but Gatekeeper <em>can</em> block it silently if:</p>
<ul>
<li>
<p>The app is <strong>unsigned</strong></p>
</li>
<li>
<p>The app is <strong>not notarized</strong></p>
</li>
<li>
<p>The user has <strong>not opened it via GUI before</strong></p>
</li>
<li>
<p>It's the <strong>first launch</strong> and macOS doesn’t trust the bundle’s origin</p>
</li>
</ul>
<p>This leads to the exact behavior you're describing:</p>
<blockquote>
<p><code inline="">open bin/OpenSpace.app</code> does nothing. No error, no log, just silence.</p>
</blockquote>
<hr>
<h2>✅ To ensure it runs (and why it might fail)</h2>
<h3>🧭 Gatekeeper Silent Failures — What’s Really Happening?</h3>
<p>When you run <code inline="">open bin/OpenSpace.app</code>:</p>
<ul>
<li>
<p>macOS may translocate the app and apply Gatekeeper checks</p>
</li>
<li>
<p>If the app is unsigned or modified, macOS <strong>may reject it without showing any UI</strong>, unless launched manually</p>
</li>
</ul>
<p>This is <em>especially true</em> if:</p>
<ul>
<li>
<p>The <code inline="">.app</code> bundle is in a location like <code inline="">~/Downloads</code>, or newly copied</p>
</li>
<li>
<p>It hasn’t been launched manually at least once</p>
</li>
<li>
<p>It’s missing a valid <code inline="">Info.plist</code>, <code inline="">Executable</code>, or has an incorrect structure</p>
</li>
</ul>
<hr>
<h2>✅ Recommended Fixes / Workarounds</h2>
<h3>✅ 1. Manually launch once via GUI to allow it</h3>
<p>Ask the user to:</p>
<ul>
<li>
<p>Right-click <code inline="">OpenSpace.app</code> in Finder</p>
</li>
<li>
<p>Click <strong>Open</strong> → macOS will show a warning about unidentified developer</p>
</li>
<li>
<p>Click <strong>Open Anyway</strong></p>
</li>
</ul>
<p>This <em>"approves"</em> the app for future runs (including via <code inline="">open</code> or double-click).</p>
<hr>
<h3>✅ 2. Remove quarantine flag</h3>
<p>If it was downloaded (even from GitHub), macOS tags it with a <strong>quarantine</strong> attribute:</p>
<pre><code class="language-bash">xattr -d com.apple.quarantine bin/OpenSpace.app
</code></pre>
<p>Do this <strong>after</strong> build and before launch. Otherwise, Gatekeeper may silently block it.</p>
<hr>
<h3>✅ 3. Use the direct binary path</h3>
<p>Instead of <code inline="">open</code>:</p>
<pre><code class="language-bash">./bin/OpenSpace.app/Contents/MacOS/OpenSpace
</code></pre>
<p>This <strong>bypasses Gatekeeper</strong> for CLI use — it's treated like any other binary and will run (if all libraries are found).</p>
<p>⚠️ However, if it uses GUI libraries (like OpenGL or SDL) that depend on macOS app sandbox behavior, this might have side effects.</p>
<hr>
<h3>✅ 4. Check for crash logs</h3>
<p>Sometimes Gatekeeper isn’t the issue — the app may crash on launch. Check logs:</p>
<pre><code class="language-bash">log show --predicate 'eventMessage contains "OpenSpace"' --last 1h
</code></pre>
<p>Or look in:</p>
<pre><code>~/Library/Logs/DiagnosticReports
</code></pre>
<hr>
<h3>✅ 5. (Optional) Code-sign the app manually (for smoother experience)</h3>
<p>If you're distributing to non-technical users:</p>
<pre><code class="language-bash">codesign --force --deep --sign - bin/OpenSpace.app
</code></pre>
<p>This <strong>disables Gatekeeper warnings</strong> for most users. They can now open the app directly or via <code inline="">open</code> without needing to go through Finder or xattr workarounds.</p>
<hr>
<h2>Summary</h2>

Method | Effect
-- | --
open bin/OpenSpace.app | May silently fail if unsigned or quarantined
./bin/OpenSpace.app/Contents/MacOS/OpenSpace | Bypasses Gatekeeper but not GUI-friendly
xattr -d com.apple.quarantine ... | Removes quarantine flag, allows normal launching
Right-click → Open | One-time override for unsigned apps
codesign | Optional, improves UX for distribution


<hr>
But only use **open OpenSpace.app** after removing the quarantine flag and launching once via GUI or right-click → Open.
</body></html>
