<html><body>
<!--StartFragment--><div class="markdown-heading"><h2 id="user-content-java-upgrade-course" class="heading-element">Java Upgrade Course</h2><a id="user-content-java-upgrade-course" class="anchor" aria-label="Permalink: Java Upgrade Course" href="https://github.com/kousen/java_upgrade/wiki#java-upgrade-course"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>
<div>
<p>Safari Books Online, <a href="https://www.safaribooksonline.com/" rel="nofollow">https://www.safaribooksonline.com/</a></p>
</div>
<div>
<p>Ken Kousen<br>
<a href="mailto:ken.kousen@kousenit.com">ken.kousen@kousenit.com</a><br>
<a href="https://twitter.com/kenkousen" rel="nofollow">@kenkousen</a></p>
</div>
<div>
<p>This document is for notes that come up during class. It’s also an easy way to share code and other materials.</p>
</div>
<div>
<ul>
<li>
<p>HTML materials: <a href="http://www.kousenit.com/java/" rel="nofollow">http://www.kousenit.com/java/</a></p>
</li>
<li>
<p>GitHub repository: <a href="https://github.com/kousen/java_upgrade">https://github.com/kousen/java_upgrade</a></p>
</li>
<li>
<p>Java 8 repository: <a href="https://github.com/kousen/java_8_recipes">https://github.com/kousen/java_8_recipes</a></p>
</li>
<li>
<p>Java 9+ repository: <a href="https://github.com/kousen/java_9_recipes">https://github.com/kousen/java_9_recipes</a></p>
</li>
<li>
<p>Java 11 documentation: <a href="https://docs.oracle.com/en/java/javase/11/" rel="nofollow">https://docs.oracle.com/en/java/javase/11/</a></p>
</li>
<li>
<p>JShell User’s Guide: <a href="https://www.oracle.com/pls/topic/lookup?ctx=javase11&amp;id=JSHEL-GUID-630F27C8-1195-4989-9F6B-2C51D46F52C8" rel="nofollow">https://www.oracle.com/pls/topic/lookup?ctx=javase11&amp;id=JSHEL-GUID-630F27C8-1195-4989-9F6B-2C51D46F52C8</a></p>
</li>
<li>
<p>JavaDocs: <a href="https://docs.oracle.com/en/java/javase/11/docs/api/overview-summary.html" rel="nofollow">https://docs.oracle.com/en/java/javase/11/docs/api/overview-summary.html</a></p>
</li>
</ul>
</div>
<div>
<p>You need Java 8 or above for this course. The repositories all have been tested under Java 11 (OpenJDK 11.0.1).</p>
</div>
<div>
<p>Java Is Still Free link (post on Medium):</p>
</div>
<div>
<p><a href="https://medium.com/@javachampions/java-is-still-free-c02aef8c9e04" rel="nofollow">https://medium.com/@javachampions/java-is-still-free-c02aef8c9e04</a></p>
</div>
<div>
<div class="markdown-heading"><h3 id="user-content-import-github-repository-into-ide" class="heading-element">Import GitHub repository into IDE</h3><a id="user-content-import-github-repository-into-ide" class="anchor" aria-label="Permalink: Import GitHub repository into IDE" href="https://github.com/kousen/java_upgrade/wiki#import-github-repository-into-ide"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div><div><div>
<dl>
<dt>IntelliJ</dt>
<dd>
<p>Import the <code>build.gradle</code> file</p>
<div>
<ol>
<li>
<p>Use <code>Open</code> if an existing project is open, or <code>Import</code> otherwise</p>
</li>
<li>
<p>Navigate to the <code>build.gradle</code> file in the root of the project</p>
</li>
<li>
<p>Accept all the defaults in the <em>Import</em> wizard</p>
</li>
</ol>
</div>
</dd>
<dt>Eclipse</dt>
<dd>
<p>Create an Eclipse project and import it</p>
<div>
<ol>
<li>
<p>From a command prompt, execute <code>&gt;gradlew cleanEclipse eclipse</code></p>
</li>
<li>
<p>Use File → Open → General → Existing Projects Into Workspace → navigate to the root of the project and select it</p>
</li>
</ol>
</div>
</dd>
</dl>
</div>
</div>
<div>
<div class="markdown-heading"><h3 id="user-content-setting-a-gradle-proxy-if-necessary" class="heading-element">Setting a Gradle proxy (if necessary)</h3><a id="user-content-setting-a-gradle-proxy-if-necessary" class="anchor" aria-label="Permalink: Setting a Gradle proxy (if necessary)" href="https://github.com/kousen/java_upgrade/wiki#setting-a-gradle-proxy-if-necessary"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div><div>
<p>If you have a proxy to configure, create a file called <code>gradle.properties</code> in either the project root directory or in <code>~/.gradle</code> (create that folder if necessary) and add:</p>
</div>
<div>
<div>
<div class="highlight highlight-source-groovy notranslate position-relative overflow-auto"><pre>systemProp<span class="pl-k">.</span>http<span class="pl-k">.</span>proxyHost<span class="pl-k">=</span>www<span class="pl-k">.</span>somehost<span class="pl-k">.</span>org
systemProp<span class="pl-k">.</span>http<span class="pl-k">.</span>proxyPort<span class="pl-k">=</span><span class="pl-c1">8080</span>
systemProp<span class="pl-k">.</span>http<span class="pl-k">.</span>proxyUser<span class="pl-k">=</span>userid
systemProp<span class="pl-k">.</span>http<span class="pl-k">.</span>proxyPassword<span class="pl-k">=</span>password
systemProp<span class="pl-k">.</span>http<span class="pl-k">.</span>nonProxyHosts<span class="pl-k">=</span><span class="pl-k">*</span><span class="pl-k">.</span>nonproxyrepos<span class="pl-k">.</span>com|localhost

systemProp<span class="pl-k">.</span>https<span class="pl-k">.</span>proxyHost<span class="pl-k">=</span>www<span class="pl-k">.</span>somehost<span class="pl-k">.</span>org
systemProp<span class="pl-k">.</span>https<span class="pl-k">.</span>proxyPort<span class="pl-k">=</span><span class="pl-c1">8080</span>
systemProp<span class="pl-k">.</span>https<span class="pl-k">.</span>proxyUser<span class="pl-k">=</span>userid
systemProp<span class="pl-k">.</span>https<span class="pl-k">.</span>proxyPassword<span class="pl-k">=</span>password
systemProp<span class="pl-k">.</span>https<span class="pl-k">.</span>nonProxyHosts<span class="pl-k">=</span><span class="pl-k">*</span><span class="pl-k">.</span>nonproxyrepos<span class="pl-k">.</span>com|localhost</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div></div></div><div><div><div><div>
<p>Java Updates since 1.8:</p>
</div>
<div>
<p><a href="https://docs.oracle.com/en/java/javase/11/language/index.html#JSLAN-GUID-8693D1DF-3DE3-4588-ABA8-397C65B4169A" rel="nofollow">https://docs.oracle.com/en/java/javase/11/language/index.html#JSLAN-GUID-8693D1DF-3DE3-4588-ABA8-397C65B4169A</a></p>
</div>
<div>
<p>Java 9 added Java Platform Module System (JPMS)<br></p>
</div>
<div>
<p>See Jigsaw docs at OpenJDK: <a href="http://openjdk.java.net/projects/jigsaw/" rel="nofollow">http://openjdk.java.net/projects/jigsaw/</a></p>
</div>
<div>
<p>Java 10 added Local Variable Type Inference (LVTI)</p>
</div>
<div>
<p>See style guide at <a href="http://openjdk.java.net/projects/amber/LVTIstyle.html" rel="nofollow">http://openjdk.java.net/projects/amber/LVTIstyle.html</a></p>
</div>
</div>
</div>
</div>
<div>
<div class="markdown-heading"><h2 id="user-content-additional-topics-if-time-available" class="heading-element">Additional topics (if time available)</h2><a id="user-content-additional-topics-if-time-available" class="anchor" aria-label="Permalink: Additional topics (if time available)" href="https://github.com/kousen/java_upgrade/wiki#additional-topics-if-time-available"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div><div><div>
<div>
<p>(Some are on the outline, but some aren’t)</p>
</div>
<div>
<ul>
<li>
<p>Optional</p>
</li>
<li>
<p>File I/O</p>
</li>
<li>
<p>Lazy streams</p>
</li>
<li>
<p>Deferred execution</p>
</li>
<li>
<p>The <code>peek</code> method</p>
</li>
<li>
<p>Boxed streams</p>
</li>
<li>
<p><code>map</code> vs <code>flatMap</code></p>
</li>
<li>
<p>Closure composition</p>
</li>
<li>
<p>The <code>reduce</code> method</p>
</li>
<li>
<p>Exception handling</p>
</li>
<li>
<p>Partitioning and grouping</p>
</li>
<li>
<p>Downstream collectors</p>
</li>
<li>
<p>The <code>java.time</code> package</p>
</li>
</ul>
</div>
</div>
</div>
<div>
<div class="markdown-heading"><h2 id="user-content-parallel-streams" class="heading-element">Parallel streams</h2><a id="user-content-parallel-streams" class="anchor" aria-label="Permalink: Parallel streams" href="https://github.com/kousen/java_upgrade/wiki#parallel-streams"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div><div><div>
<div>
<p>For parallelization to be beneficial:</p>
</div>
<div>
<ul>
<li>
<p>Either a lot of data, or a process that takes a lot of time per element</p>
</li>
<li>
<p>Data that is easy to partition</p>
</li>
<li>
<p>The operations must be stateless and associative</p>
</li>
</ul>
</div>
<div>
<p>Java streams by default use a <code>ForkJoinPool</code> whose size matches the number of processors.</p>
</div>
</div>
</div>
<div>
<div class="markdown-heading"><h2 id="user-content-references" class="heading-element">References</h2><a id="user-content-references" class="anchor" aria-label="Permalink: References" href="https://github.com/kousen/java_upgrade/wiki#references"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div>
<div>

Note | Links are given for Safari Books Online when available.
-- | --



</div>
<div>
<div class="markdown-heading"><h3 id="user-content-books" class="heading-element">Books</h3><a id="user-content-books" class="anchor" aria-label="Permalink: Books" href="https://github.com/kousen/java_upgrade/wiki#books"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div><div><div>
<ul>
<li>
<p><em>Modern Java Recipes</em>, me, O’Reilly Media,
<a href="https://www.safaribooksonline.com/library/view/modern-java-recipes/9781491973165/" rel="nofollow">https://www.safaribooksonline.com/library/view/modern-java-recipes/9781491973165/</a></p>
</li>
<li>
<p><em>Modern Java in Action</em>, Urma, Fusco, and Mycroft, Manning,
<a href="https://www.manning.com/books/modern-java-in-action" rel="nofollow">https://www.manning.com/books/modern-java-in-action</a></p>
</li>
<li>
<p><em>Java SE 8 for the Really Impatient</em>, Horstmann, Addison-Wesley,
<a href="https://learning.oreilly.com/library/view/java-se-8/9780133430202/" rel="nofollow">https://learning.oreilly.com/library/view/java-se-8/9780133430202/</a></p>
</li>
<li>
<p><em>Functional Programming in Java</em>, Subramaniam, Pragmatic Bookshelf,
<a href="https://www.safaribooksonline.com/library/view/functional-programming-in/9781941222690/" rel="nofollow">https://www.safaribooksonline.com/library/view/functional-programming-in/9781941222690/</a></p>
</li>
</ul>
</div>
</div>
<div>
<div class="markdown-heading"><h3 id="user-content-video-courses" class="heading-element">Video courses</h3><a id="user-content-video-courses" class="anchor" aria-label="Permalink: Video courses" href="https://github.com/kousen/java_upgrade/wiki#video-courses"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div></div><div>
<ul>
<li>
<p><em>Advanced Java Development</em>,
<a href="https://www.safaribooksonline.com/library/view/advanced-java-development/9781491960400/" rel="nofollow">https://www.safaribooksonline.com/library/view/advanced-java-development/9781491960400/</a></p>
</li>
<li>
<p><em>Understanding Java 8 Generics</em>,
<a href="https://www.safaribooksonline.com/library/view/understanding-java-8/9781491978153/" rel="nofollow">https://www.safaribooksonline.com/library/view/understanding-java-8/9781491978153/</a></p>
</li>
<li>
<p><em>Spring Framework Essentials</em>,
<a href="https://www.safaribooksonline.com/library/view/spring-framework-essentials/9781491942680/" rel="nofollow">https://www.safaribooksonline.com/library/view/spring-framework-essentials/9781491942680/</a></p>
</li>
<li>
<p><em>Reactive Spring</em>,
<a href="https://www.safaribooksonline.com/library/view/reactive-spring/9781492025733/" rel="nofollow">https://www.safaribooksonline.com/library/view/reactive-spring/9781492025733/</a></p>
</li>
</ul>
</div><!--EndFragment-->
</body>
</html>Java Upgrade Course

Safari Books Online, https://www.safaribooksonline.com/

Ken Kousen
[ken.kousen@kousenit.com](mailto:ken.kousen@kousenit.com)
[@kenkousen](https://twitter.com/kenkousen)

This document is for notes that come up during class. It’s also an easy way to share code and other materials.

    HTML materials: http://www.kousenit.com/java/

    GitHub repository: https://github.com/kousen/java_upgrade

    Java 8 repository: https://github.com/kousen/java_8_recipes

    Java 9+ repository: https://github.com/kousen/java_9_recipes

    Java 11 documentation: https://docs.oracle.com/en/java/javase/11/

    JShell User’s Guide: https://www.oracle.com/pls/topic/lookup?ctx=javase11&id=JSHEL-GUID-630F27C8-1195-4989-9F6B-2C51D46F52C8

    JavaDocs: https://docs.oracle.com/en/java/javase/11/docs/api/overview-summary.html

You need Java 8 or above for this course. The repositories all have been tested under Java 11 (OpenJDK 11.0.1).

Java Is Still Free link (post on Medium):

https://medium.com/@javachampions/java-is-still-free-c02aef8c9e04
Import GitHub repository into IDE

IntelliJ

    Import the build.gradle file

        Use Open if an existing project is open, or Import otherwise

        Navigate to the build.gradle file in the root of the project

        Accept all the defaults in the Import wizard

Eclipse

    Create an Eclipse project and import it

        From a command prompt, execute >gradlew cleanEclipse eclipse

        Use File → Open → General → Existing Projects Into Workspace → navigate to the root of the project and select it

Setting a Gradle proxy (if necessary)

If you have a proxy to configure, create a file called gradle.properties in either the project root directory or in ~/.gradle (create that folder if necessary) and add:

systemProp.http.proxyHost=www.somehost.org
systemProp.http.proxyPort=8080
systemProp.http.proxyUser=userid
systemProp.http.proxyPassword=password
systemProp.http.nonProxyHosts=*.nonproxyrepos.com|localhost

systemProp.https.proxyHost=www.somehost.org
systemProp.https.proxyPort=8080
systemProp.https.proxyUser=userid
systemProp.https.proxyPassword=password
systemProp.https.nonProxyHosts=*.nonproxyrepos.com|localhost

Java Updates since 1.8:

https://docs.oracle.com/en/java/javase/11/language/index.html#JSLAN-GUID-8693D1DF-3DE3-4588-ABA8-397C65B4169A

Java 9 added Java Platform Module System (JPMS)

See Jigsaw docs at OpenJDK: http://openjdk.java.net/projects/jigsaw/

Java 10 added Local Variable Type Inference (LVTI)

See style guide at http://openjdk.java.net/projects/amber/LVTIstyle.html
Additional topics (if time available)

(Some are on the outline, but some aren’t)

    Optional

    File I/O

    Lazy streams

    Deferred execution

    The peek method

    Boxed streams

    map vs flatMap

    Closure composition

    The reduce method

    Exception handling

    Partitioning and grouping

    Downstream collectors

    The java.time package

Parallel streams

For parallelization to be beneficial:

    Either a lot of data, or a process that takes a lot of time per element

    Data that is easy to partition

    The operations must be stateless and associative

Java streams by default use a ForkJoinPool whose size matches the number of processors.
References
Note
	Links are given for Safari Books Online when available.
Books

    Modern Java Recipes, me, O’Reilly Media, https://www.safaribooksonline.com/library/view/modern-java-recipes/9781491973165/

    Modern Java in Action, Urma, Fusco, and Mycroft, Manning, https://www.manning.com/books/modern-java-in-action

    Java SE 8 for the Really Impatient, Horstmann, Addison-Wesley, https://learning.oreilly.com/library/view/java-se-8/9780133430202/

    Functional Programming in Java, Subramaniam, Pragmatic Bookshelf, https://www.safaribooksonline.com/library/view/functional-programming-in/9781941222690/

Video courses

    Advanced Java Development, https://www.safaribooksonline.com/library/view/advanced-java-development/9781491960400/

    Understanding Java 8 Generics, https://www.safaribooksonline.com/library/view/understanding-java-8/9781491978153/

    Spring Framework Essentials, https://www.safaribooksonline.com/library/view/spring-framework-essentials/9781491942680/

    Reactive Spring, https://www.safaribooksonline.com/library/view/reactive-spring/9781492025733/