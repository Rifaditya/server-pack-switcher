<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge&amp;logo=modrinth" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Server--Side_Only-success?style=for-the-badge" alt="100% Server-Side">
  <img src="https://img.shields.io/badge/Language-Java_17_to_25-orange?style=for-the-badge&amp;logo=java" alt="Java 17 to 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-1.20.1%20to%2026.2-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 to 26.2">
</p>
<h2>Server Pack Switcher</h2>
<blockquote><p><strong>"Dynamic, player-driven server resource pack switching with automatic Modrinth resolution and persistent player preferences."</strong></p></blockquote>
<p>Dedicated Minecraft servers normally lock every connecting player into a single global <code>server.properties</code> resource pack.</p>
<p><strong>Server Pack Switcher</strong> runs entirely on the server and sends clean <code>ClientboundResourcePackPopPacket</code> / <code>ClientboundResourcePackPushPacket</code> packets on demand via <code>/pack</code>, remembering each player's chosen look across reconnects — with zero client mod installation required.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Server-Side Compatibility:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (<code>1.20.1</code>, <code>1.21.1</code>, <code>1.21.11</code>, <code>26.2</code>). Download the build matching your server's Minecraft version. - <strong>100% Server-Side Only:</strong> Unmodified vanilla clients can join your server and switch packs with standard <code>/pack</code> commands. - <strong>Required Dependencies (Server):</strong> Requires <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong> and <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong>.</p></blockquote>
<hr>
<h2>Features</h2>
<ul>
  <li><strong>Player-Driven Swapping (<code>/pack <name></code>):</strong> Players switch between server-curated resource packs directly via chat without reconnecting.</li>
  <li><strong>Persistent Reconnect Preferences (<code>PlayerPreferences</code>):</strong> Stores each player's selected pack by UUID so their preferred pack pushes automatically when they rejoin.</li>
  <li><strong>Async Modrinth Pack Resolution (<code>PackConfig</code>):</strong> Provide a Modrinth project slug, URL, or version ID — the server asynchronously resolves the latest <code>.zip</code> download URL and SHA-1 hash from the Modrinth API without manual hash maintenance.</li>
  <li><strong>Clean Pop-Before-Push Swapping:</strong> Sends <code>ClientboundResourcePackPopPacket</code> for the previously selected pack before pushing the new pack so server packs never stack unintentionally.</li>
  <li><strong>Operator Override &amp; Live Reload:</strong> Server admins can push or clear packs for specific players (<code>@a</code>, targets) and reload JSON configs live with <code>/pack reload</code>.</li>
</ul>
<hr>
<h2>Configuration (<code>config/serverpackswitcher.json</code>)</h2>
<p>Created automatically on first startup. Configure packs via Modrinth links/slugs or direct <code>.zip</code> URLs:</p>
<pre><code>{
  &quot;packs&quot;: {
    &quot;freshanimations&quot;: {
      &quot;modrinth&quot;: &quot;https://modrinth.com/resourcepack/fresh-animations&quot;,
      &quot;required&quot;: false,
      &quot;prompt&quot;: &quot;Would you like to apply Fresh Animations?&quot;
    },
    &quot;custom_pack&quot;: {
      &quot;url&quot;: &quot;https://example.com/custom_pack.zip&quot;,
      &quot;hash&quot;: &quot;da39a3ee5e6b4b0d3255bfef95601890afd80709&quot;,
      &quot;required&quot;: false,
      &quot;prompt&quot;: &quot;Apply custom server pack?&quot;
    }
  }
}</code></pre>
<h3>Config Fields</h3>
<ul>
  <li><code>modrinth</code> <em>(Optional String)</em>: Modrinth resource pack URL, slug, or version ID (auto-resolves file URL and SHA-1 hash).</li>
  <li><code>url</code> <em>(Required if <code>modrinth</code> omitted)</em>: Direct download link to a <code>.zip</code> resource pack.</li>
  <li><code>hash</code> <em>(Optional String)</em>: 40-character hexadecimal SHA-1 digest for client caching.</li>
  <li><code>required</code> <em>(Optional Boolean, default <code>false</code>)</em>: Marks the resource pack prompt as mandatory on supported clients.</li>
  <li><code>prompt</code> <em>(Optional String)</em>: Custom message shown in the client download prompt.</li>
</ul>
<hr>
<h2>Commands (<code>/pack</code>)</h2>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Permission</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/pack list</code></td>
      <td>Everyone</td>
      <td>Lists all configured server resource packs</td>
    </tr>
    <tr>
      <td><code>/pack <pack_name></code></td>
      <td>Everyone</td>
      <td>Applies a configured pack to yourself and saves preference</td>
    </tr>
    <tr>
      <td><code>/pack apply <pack_name></code></td>
      <td>Everyone</td>
      <td>Explicit alias for <code>/pack <pack_name></code></td>
    </tr>
    <tr>
      <td><code>/pack pop</code> / <code>/pack clear</code></td>
      <td>Everyone</td>
      <td>Removes your active switched resource pack</td>
    </tr>
    <tr>
      <td><code>/pack apply <pack_name> <targets></code></td>
      <td>Operators</td>
      <td>Pushes a pack onto specified target players</td>
    </tr>
    <tr>
      <td><code>/pack pop <targets></code> / <code>/pack clear <targets></code></td>
      <td>Operators</td>
      <td>Clears active packs from target players</td>
    </tr>
    <tr>
      <td><code>/pack reload</code></td>
      <td>Operators</td>
      <td>Reloads <code>config/serverpackswitcher.json</code> and refreshes Modrinth metadata</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Compatibility &amp; Supported Anchors</h2>
<table>
  <thead>
    <tr>
      <th>Minecraft Target</th>
      <th>Mod Version</th>
      <th>Java Target</th>
      <th>Dasik Library</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>MC <code>1.20.1</code></strong></td>
      <td><code>1.0.0+1.20.1</code></td>
      <td><code>Java 17</code></td>
      <td><code>1.4.0+1.20.1</code></td>
    </tr>
    <tr>
      <td><strong>MC <code>1.21.1</code></strong></td>
      <td><code>1.0.0+1.21.1</code></td>
      <td><code>Java 21</code></td>
      <td><code>1.4.0+1.21.1</code></td>
    </tr>
    <tr>
      <td><strong>MC <code>1.21.11</code></strong></td>
      <td><code>1.0.0+1.21.11</code></td>
      <td><code>Java 21</code></td>
      <td><code>1.4.0+1.21.11</code></td>
    </tr>
    <tr>
      <td><strong>MC <code>26.2</code></strong></td>
      <td><code>1.0.3</code></td>
      <td><code>Java 25</code></td>
      <td><code>>=1.8.2</code></td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Install Instructions</h2>
<ol>
  <li>Install Fabric Loader, <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong>, and <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong> on your server.</li>
  <li>Place the <strong>Server Pack Switcher</strong> JAR matching your Minecraft version inside the server <code>mods/</code> folder.</li>
  <li>Start the server once to generate <code>config/serverpackswitcher.json</code>, configure your packs, and run <code>/pack reload</code>.</li>
</ol>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author / Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Source &amp; Issues</strong></td>
      <td><a href="https://github.com/Rifaditya/server-pack-switcher">GitHub Repository</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/server-pack-switcher/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Description last updated: December 16, 2026</em>
</p>