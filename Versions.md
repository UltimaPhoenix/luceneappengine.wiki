# Features and compatibility matrix for Lucene/LAE
| **Release Date** | **LAE Version** | **Lucene Version** | **Memcached enabled** | **Deprecated** | **Min Java** | **Objectify** | **Guava** |
|:-----------------|:----------------|:-------------------|:----------------------|:---------------|:-------------|:--------------|:----------|
| 2015-07-05       | 3.0.0           | 5.0.x              | Yes                   | No             | **1.7**      | 5.1.x         | 18.x      |
| 2014-09-17       | 2.2.0           | 4.9.x, 4.10.x      | Yes                   | No             | **1.7**      | 5.0.x         | 17.x      |
| 2014-08-10       | 2.1.0           | 4.9.x              | Yes                   | No             | **1.7**      | 5.0.x         | 17.x      |
| 2014-07-23       | 2.0.1           | 4.8.x              | Yes                   | No             | **1.7**      | 5.0.x         | 17.x      |
| 2014-05-20       | 2.0.0           | 4.8.x              | Yes                   | Yes            | **1.7**      | 4.1.x         | 14.x      |
| 2014-04-05       | 1.2.0           | 4.7.x              | Yes                   | Yes            | 1.6          | 4.1.x         | 14.x      |
| 2014-04-05       | 1.1.0           | 4.6.x              | Yes                   | Yes            | 1.6          | 4.1.x         | 14.x      |
| 2014-03-04       | 1.0.3           | 4.0.x, 4.1.x, 4.2.x, 4.3.x, 4.4.x, 4.5.x | Yes                   | Yes            | 1.6          | 4.0           | 14.x      |

# Features and compatibility matrix for Lucene/LAE 3.x.x
Discontinued, refer to [previous site](https://code.google.com/p/lucene-appengine)

# Example of configuration to fill in
Below the list of available version in [maven central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.googlecode.luceneappengine%22).

if you want the latest snapshot add the sonatype snapshot repository https://oss.sonatype.org/content/repositories/snapshots/.

Every version in released with the same groupId and artifactId so you can manage the release of every new  version with a maven properties and
```
	<dependencies>
		<dependency>
			<groupId>com.googlecode.luceneappengine</groupId>
			<artifactId>luceneappengine</artifactId>
			<version>${lucene.appengine.version}</version>
		</dependency>
		<dependency>
        	        <groupId>org.apache.lucene</groupId>
                	<artifactId>lucene-core</artifactId>
	                <version>${lucene.version}</version>
        	</dependency>
	        <dependency>
        	        <groupId>org.apache.lucene</groupId>
                	<artifactId>lucene-analyzers-common</artifactId>
	                <version>${lucene.version}</version>
        	</dependency>
...
	</dependencies>
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<maven.compiler.source>1.7</maven.compiler.source>
		<maven.compiler.target>1.7</maven.compiler.target>
		<lucene.version>[Your Lucene version]</lucene.version>
		<lucene.appengine.version>[Your LAE version]</lucene.appengine.version>
...
	</properties>
```