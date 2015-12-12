This page lists other maven artifacts to use with docbkx-tools

# Artifacts we contributed

## docbook-xml

Maven artifacts containing the XSL Schemas (XSD, RNG ...).

```xml
<dependency>
  <groupId>net.sf.docbook</groupId>
  <artifactId>docbook-xml</artifactId>
  <version>5.0-all</version>
  <type>zip</type>
  <classifier>resources</classifier>
</dependency>
```

## docbook-xsl

Maven artifacts containing the XSL stylesheets (namespaced version)

```xml
<dependency>
  <groupId>net.sf.docbook</groupId>
  <artifactId>docbook-xsl</artifactId>
  <version>1.75.2</version>
  <type>zip</type>
  <classifier>ns-resources</classifier>
</dependency>
```

And not namespaced version:

```xml
<dependency>
  <groupId>net.sf.docbook</groupId>
  <artifactId>docbook-xsl</artifactId>
  <version>1.75.2</version>
  <type>zip</type>
  <classifier>resources</classifier>
</dependency>
```

## docbook-xsl-saxon

Maven artifact containing DocBook XSL Saxon extension

```xml
<dependency>
  <groupId>net.sf.docbook</groupId> 
  <artifactId>docbook-xsl-saxon</artifactId>  
  <version>1.0.0</version>
</dependency>
```

## docbook-xsl-xalan

Maven artifact containing DocBook XSL Xalan extension

```xml
<dependency>
  <groupId>net.sf.docbook</groupId> 
  <artifactId>docbook-xsl-xalan</artifactId>  
  <version>1.0.0</version>
</dependency>
```

## xslthl 

Maven artifact containing XSLT syntax highlighting

```xml
<dependency>
  <groupId>net.sf.xslthl</groupId> 
  <artifactId>xslthl</artifactId> 
  <version>2.0.1</version>
</dependency>
```

## fop-hyph

Maven artifacts containing FOP XML Hyphenation Patterns

```xml
<dependency>
  <groupId>net.sf.offo</groupId>
  <artifactId>fop-hyph</artifactId>
  <version>1.2</version>
</dependency>
```
