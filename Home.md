<html><head></head><body><h1>SeasonJob</h1><p>A lightweight and extensible Roleplay Jobs plugin for Paper/Spigot servers.</p><blockquote><p><strong>Note</strong><br>The bugs shown in the <strong>v2.0.0</strong> showcase video have been fixed in <strong>v3.0.0</strong>.</p></blockquote><hr><h2>🎥 Showcase</h2><p>Watch the plugin in action:</p><p><a href="https://youtu.be/YoyzRJ2In7A?si=mT35zt9tTkGVwdrJ">https://youtu.be/YoyzRJ2In7A?si=mT35zt9tTkGVwdrJ</a></p><hr><h1>Installation</h1><h2>Maven</h2><p>Add the JitPack repository:</p><pre><code class="language-xml">&lt;repositories&gt;
    &lt;repository&gt;
        &lt;id&gt;jitpack.io&lt;/id&gt;
        &lt;url&gt;https://jitpack.io&lt;/url&gt;
    &lt;/repository&gt;
&lt;/repositories&gt;
</code></pre><p>Add the dependency:</p><pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;com.github.Parham099&lt;/groupId&gt;
    &lt;artifactId&gt;SeasonJob&lt;/artifactId&gt;
    &lt;version&gt;3.0.0&lt;/version&gt;
&lt;/dependency&gt;
</code></pre><hr><h2>Gradle (Groovy)</h2><pre><code class="language-gradle">repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.Parham099:SeasonJob:3.0.0'
}
</code></pre><hr><h2>Gradle (Kotlin DSL)</h2><pre><code class="language-kotlin">repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.Parham099:SeasonJob:3.0.0")
}
</code></pre><hr><h1>PlaceholderAPI</h1><p>SeasonJob supports PlaceholderAPI.</p><h3>Installation</h3><ol><li><p>Install <strong>PlaceholderAPI</strong>.</p></li><li><p>Copy the <strong>SeasonJobs Expansion</strong> into the <code>plugins/PlaceholderAPI/expansions</code> folder.</p></li><li><p>Reload PlaceholderAPI or restart your server.</p></li></ol><hr><h1>API</h1><p>The public API is available starting from <strong>SeasonJob v1.1.1</strong>.</p><p>You can create your own addons and integrations using the SeasonJob API.</p><hr><h1>Commands</h1>
Command | Description
-- | --
/job invite <player> <job> | Invite a player to your job
/job kick <player> | Remove a player from your job
/job warn <add/take/clear> <player> | Manage player warnings
/job leave | Leave your current job
/job accept | Accept a pending invitation
/job deny | Decline a pending invitation
/job info [player] | Display job information
/job listmembers [job] | Show all members of a job

<hr><h1>Developing Addons</h1><p>SeasonJob provides a simple API for creating addons and integrations.</p><p>Create your own extensions, publish them, and help expand the SeasonJob ecosystem.</p><p>⭐ If you like this project, don't forget to leave a star on GitHub!</p></body></html>