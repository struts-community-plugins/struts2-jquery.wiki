# Frequently Asked Questions.

## Overview

### Why Struts2 jQuery Plugin

  * The Struts2 jQuery Plugin give you an easy integration of ajax and widgets.
  * The current Struts2 Dojo Plugin is deprecated and will not be distributed with Struts 2.5 anymore.
  * jQuery is one of the most used javascript frameworks. See [Google Trends](http://www.google.com/trends?q=javascript+jquery%2C+javascript+dojo%2C+javascript+prototype&ctab=0&geo=all&date=all&sort=0)

### Why Struts2 jQuery Plugin instead of plain jQuery Programming

Let us take a look on a normal real world example. An AJAX call to an action with indicator and effect afterwards.

The code without Struts2 jQuery Plugin:

	<div id="result">Result Div</div>
	<s:url var="ajax" value="/ajax1.action"/>
	<a id="ajaxlink" href="javascript:void(0)">Run AJAX Action</a>
	<img id="indicator" src="images/indicator.gif" alt="Loading..." style="display:none"/>
	<script type="text/javascript">
	$("#ajaxlink").click(function()
	{
	 $("#indicator").show();
	 $("#result").load("<s:property value="ajax"/>", { }, function(){
		 $("#indicator"").hide();
		 $("#result").effect("highlight", {}, 2000);
	 });
	});
	</script>

The same code with Struts2 jQuery Plugin:

	<div id="result">Result Div</div>
	<s:url var="ajax" value="/ajax1.action"/>
	<sj:a id="ajaxlink" href="%{ajax}" indicator="indicator" targets="result" effect="highlight">
	  Run AJAX Action
	</sj:a>
	<img id="indicator" src="images/indicator.gif" alt="Loading..." style="display:none"/>

  * save a lot off boilerplate code
  * make your JSP better readable
  * benefit from Community feedback
  * use best practice and widely proven code
  * support for AJAX form validation

## Installation

### How can I use the Plugin?

  * [Download](https://oss.sonatype.org/content/groups/staging/com/jgeppert/struts2/jquery/) the struts2-jquery-plugin-x.x.x.jar
  * Put it into your Classpath (WEB-INF/lib)
  * Add the Tag-Lib to your JSP `<%@ taglib prefix="sj" uri="/struts-jquery-tags"%>`
  * Place the [HeadTag Head Tag] inside your html head tags

### How can I use the Plugin from Maven?

Since version 1.8.3 the plugin is found in the central Maven repository. Just add to your dependencies section:

	<dependencies>
		...
		<dependency>
			<groupId>com.jgeppert.struts2.jquery</groupId>
			<artifactId>struts2-jquery-plugin</artifactId>
			<version>3.7.1</version>
		</dependency>
		<dependency>
			<groupId>com.jgeppert.struts2.jquery</groupId>
			<artifactId>struts2-jquery-grid-plugin</artifactId>
			<version>3.7.1</version>
		</dependency>
		<dependency>
			<groupId>com.jgeppert.struts2.jquery</groupId>
			<artifactId>struts2-jquery-richtext-plugin</artifactId>
			<version>3.7.1</version>
		</dependency>
		<dependency>
			<groupId>com.jgeppert.struts2.jquery</groupId>
			<artifactId>struts2-jquery-tree-plugin</artifactId>
			<version>3.7.1</version>
		</dependency>
		<dependency>
			<groupId>com.jgeppert.struts2.jquery</groupId>
			<artifactId>struts2-jquery-mobile-plugin</artifactId>
			<version>3.7.1</version>
		</dependency>
		...
	</dependencies>

To access SNAPSHOT builds, you need to declare the snapshot repository lookup in your pom.xml:

	...
	<repositories>
		...
		<repository>
			<id>sonatype.oss.snapshots</id>
			<name>Sonatype OSS Snapshot Repository</name>
			<url>http://oss.sonatype.org/content/repositories/snapshots</url>
			<releases>false</releases>
			<snapshots>true</snapshots>
		</repository>
	</repositories>
	...

Previous versions are not found in the central Maven repository. To access them, you have to declare the project's internal staging or snapshot repository to your project's pom.xml:

	...
	<repositories>
		...
		<repository>
			<id>struts2-jquery.staging</id>
			<name>Struts 2 jQuery Plugin Staging Repository</name>
			<url>http://struts2-jquery.googlecode.com/svn/maven/staging</url>
		</repository>
	</repositories>
	...

If you want to be able to reference historic snapshot builds, you would extend the setup as follows:

	...
	<repositories>
		...
		<repository>
			<id>struts2-jquery.staging</id>
			<name>Struts 2 jQuery Plugin Staging Repository</name>
			<url>http://struts2-jquery.googlecode.com/svn/maven/staging</url>
			<releases>true</releases>
			<snapshots>false</snapshots>
		</repository>
		<repository>
			<id>struts2-jquery.snapshots</id>
			<name>Struts 2 jQuery Plugin Snapshots and Test Builds Repository</name>
			<url>http://struts2-jquery.googlecode.com/svn/maven/snapshots</url>
			<releases>false</releases>
			<snapshots>true</snapshots>
		</repository>
	</repositories>
	...

* Please note that all versions of the plugin after 1.8.3 will not be distributed to the project's internal Maven repository any more, since they are now found in the central repository *

### Can I use my own Theme?

Yes, see details about theming in the [[HeadTag|Head Tag Wiki]].

## Performance

### Can I use Google as CDN?

Yes, just set the *loadFromGoogle* Attribute in the [[HeadTag|Head Tag]] to *true*.

## Development

### How can I make a Contribution?

Struts2 jQuery Plugin is Open Source Software, which means anyone can use it and contribute.
It also means community support is important to make it a really solid and long-lasting project.

Any help and feedback is welcome, either on the Issues, or on the [user group](http://groups.google.com/group/struts2-jquery).

### I like to overwrite a default JavaScript Handler

Following link explains you how to extend or replace the existing Implementation.

<http://www.jgeppert.com/2011/02/how-to-overwrite-functions-in-struts2-jquery-plugin/>


### Does a User Group exist?

For Questions around the Plugin you can use this <http://groups.google.com/group/struts2-jquery User Group>

### How can a project committer trigger a Maven repository deployment?

#### One-Time Setup
##### Configure Repository Credentials
To be able to deploy a current snapshot or release build to the SVN based Maven repository, you will need to add the following lines to your local Maven settings, usually found in $HOME/.m2/settings.xml:

	...
		<servers>
			<server>
				<id>struts2-jquery.staging</id>
				<username>[Sonatype OSS Nexus Username]</username>
				<password>[Sonatype OSS Nexus Password]</password>
			</server>
			<server>
				<id>struts2-jquery.snapshots</id>
				<username>[Sonatype OSS Nexus Username]</username>
				<password>[Sonatype OSS Nexus Password]</password>
			</server>
		</servers>
	...

##### Configure Code Signing Key
The release process requires to sign the artifacts with a valid GnuPG key. The following steps assume that you have not setup a local GnuPG infrastructure yet.
  # Get GnuPG. On Linux, your package management tool will offer it as _gpg_ or _gnupg_. See <http://gnupg.org/download/index.en.html> for downloadable binaries for MacOS and Windows.
  # If you already have a GnuPG key, you can <http://www.dewinter.com/gnupg_howto/english/GPGMiniHowto-3.html#ss3.3 import it> now and skip the next steps. This is also needed if you want to enable more machines for deployment.
  # If you don't have a key yet, generate a public/private key pair: _gpg --gen-key_. Be sure to chose a safe password and to backup the key pair afterwards (see _--export_ and _--export-secret-keys_ <http://gnupg.org/documentation/manuals/gnupg/Operational-GPG-Commands.html#Operational-GPG-Commands here>)
  # If you haven't already, upload your public key to <http://pgp.mit.edu>. The ASCII version needed for uploading can be generated with the co====d line _gpg --export --armor <ID>_

#### Deployment Process
The deployment is triggered with the following command:

_mvn -Drelease_

This will activate the release profile, including the code signing procedure and executing the the _deploy_ goal. During the deployment process you will be asked to provide your private key password which will be needed for signing the artifacts.

If you have more than one key in your private GnuPG key ring, you will also have to provide the id which you want to use for signing:

_mvn -Drelease -Dgpg.keyname=<your key ID>_

If you want to invoke custom goals, this can easily be done:

_mvn -Drelease clean deploy_

If the release is a SNAPSHOT version, you are done at this point.

If it is an official release, you need to review the artifacts now staged at [Sonatype OSS Nexus](http://oss.sonatype.org/index.html) and promote them to the central Maven repository as described in the [Promoting staged Artifacts](http://nexus.sonatype.org/oss-repository-hosting.html#6) section of the Sonatype OSS documentation.

* Please note that this will not work unless you have sufficient credentials at Sonatype OSS Nexus *