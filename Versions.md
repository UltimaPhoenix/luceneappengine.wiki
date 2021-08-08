# Features and compatibility matrix for Lucene/LAE
| ReleaseDate | LAE   | LuceneVer. | Memcached | Deprecated | Java | Objectify | Guava |
|:------------|:------|:-----------|:----|:----|:--------|:------|:-----|
| 2021-08-08  | 4.5.1 | 8.6.x, 8.7.x, 8.8.x, 8.9.x| Yes | No  | 1.8 | 5.1.x | 18.x |
| 2020-07-26  | 4.5.0 | 8.6.x, 8.7.x, 8.8.x, 8.9.x| Yes | Yes  | 1.8 | 5.1.x | 18.x |
| 2020-07-05  | 4.4.0 | 8.2.x, 8.3.x, 8.4.x, 8.5.x| Yes | No  | 1.8 | 5.1.x | 18.x |
| 2019-06-23  | 4.3.0 | 8.1.x      | Yes | No  | 1.8 | 5.1.x | 18.x |
| 2018-06-14  | 4.2.0 | 7.3.x, 7.4.x, 7.5.x, 7.6.x, 7.7.x, 8.0.x| Yes | No  | 1.8 | 5.1.x | 18.x |
| 2018-06-12  | 4.1.0 | 7.2.x      | Yes | No  | 1.8 | 5.1.x | 18.x |
| 2018-06-12  | 4.0.0 | 7.1.x      | Yes | No  | 1.8 | 5.1.x | 18.x |
| 2016-04-23  | 3.4.0 | 5.5.x      | Yes | No  | 1.7 | 5.1.x | 18.x |
| 2015-12-27  | 3.3.0 | 5.4.x      | Yes | No  | 1.7 | 5.1.x | 18.x |
| 2015-11-01  | 3.2.0 | 5.3.x      | Yes | No  | 1.7 | 5.1.x | 18.x |
| 2015-09-27  | 3.1.1 | 5.[1,2].x  | Yes | No  | 1.7 | 5.1.x | 18.x |
| 2015-07-05  | 3.1.0 | 5.1.x(read)| Yes | Yes | 1.7 | 5.1.x | 18.x |
| 2015-07-05  | 3.0.0 | 5.0.x      | Yes | No  | 1.7 | 5.1.x | 18.x |
| 2014-09-17  | 2.2.0 | 4.[9,10].x | Yes | No  | 1.7 | 5.0.x | 17.x |
| 2014-08-10  | 2.1.0 | 4.9.x      | Yes | No  | 1.7 | 5.0.x | 17.x |
| 2014-07-23  | 2.0.1 | 4.8.x      | Yes | No  | 1.7 | 5.0.x | 17.x |
| 2014-05-20  | 2.0.0 | 4.8.x      | Yes | Yes | 1.7 | 4.1.x | 14.x |
| 2014-04-05  | 1.2.0 | 4.7.x      | Yes | Yes | 1.6 | 4.1.x | 14.x |
| 2014-04-05  | 1.1.0 | 4.6.x      | Yes | Yes | 1.6 | 4.1.x | 14.x |
| 2014-03-04  | 1.0.3 | 4.[0-5].x  | Yes | Yes | 1.6 | 4.0   | 14.x |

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
	<maven.compiler.source>1.8</maven.compiler.source>
	<maven.compiler.target>1.8</maven.compiler.target>
	<lucene.version>[Your Lucene version]</lucene.version>
	<lucene.appengine.version>[Your LAE version]</lucene.appengine.version>
...
</properties>
```