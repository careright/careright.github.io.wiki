# XSL-FO Template Editing

The following aspects of the default template can be tweaked to get different printing results

## Header Image

```
  <xsl:template name="layout-header">
    <fo:block text-align="center" width="210mm">
      <fo:external-graphic src="system_images/default" />
    </fo:block>
  </xsl:template>
```

Change  @system_images/default@ to be the code of the system image

e.g.

```
  <xsl:template name="layout-header">
    <fo:block text-align="center" width="210mm">
      <fo:external-graphic src="system_images/lh2" />
    </fo:block>
  </xsl:template>
```

!image-code.png!

## Setting the margins

You can change the main margin from the default @10mm@ by setting the simepl-page-master left-margin value

Default:
```
        <fo:simple-page-master master-name="simple" page-height="297mm" page-width="210mm" 
            margin-top="10mm" margin-bottom="10mm" margin-left="10mm" margin-right="10mm">
```

Change to 30mm:
```
        <fo:simple-page-master master-name="simple" page-height="297mm" page-width="210mm" 
            margin-top="10mm" margin-bottom="10mm" margin-left="30mm" margin-right="10mm">
```

The address printing position defaults to @35mm@. This is the page margin of @10mm@ plus the address margin of @25mm@

You could align all the text to be a consistent @20mm@ by changing the page margin to 20mm and address left margins to 0:

```
        <fo:simple-page-master master-name="simple" page-height="297mm" page-width="210mm" 
            margin-top="10mm" margin-bottom="10mm" margin-left="20mm" margin-right="10mm">

....

  <xsl:template name="layout-address">
    <fo:block text-align="left" margin-left="0" margin-bottom="10mm">
      <xsl:copy-of select="hshtml:html2fo($printto, 0.60)"/>
    </fo:block>
  </xsl:template>

```

## Setting letter font size

The template doesn't define the letter text size by default. To set this you add a font-size to the letter body fo:block

```
  <xsl:template name="layout-body">
    <fo:block  text-align="left" font-size="10pt">
      <xsl:copy-of select="hshtml:html2fo($letter-body, 0.60)"/>
    </fo:block>
  </xsl:template>
```

## Different templates on different pages

Sometimes clients require different template for each page eg they only want the first page to have the letterhead 
To do this use something like the following
```

<fo:layout-master-set>
  <fo:simple-page-master master-name="first-page" page-height="297mm" page-width="210mm"
            margin-top="10mm" margin-bottom="10mm" margin-left="10mm" margin-right="10mm">
    <fo:region-body region-name="xsl-region-body" margin-bottom="5mm" margin-top="50mm"/>
    <fo:region-before region-name="xsl-region-before" extent="50mm"/>
    <fo:region-after region-name="xsl-region-after" extent="5mm"/>
  </fo:simple-page-master>
  <fo:simple-page-master master-name="other-page" page-height="297mm" page-width="210mm"
            margin-top="10mm" margin-bottom="10mm" margin-left="10mm" margin-right="10mm">
    <fo:region-body region-name="xsl-region-body" margin-bottom="5mm" margin-top="5mm"/>
    <fo:region-after region-name="xsl-region-after" extent="5mm"/>
  </fo:simple-page-master>
  <fo:page-sequence-master master-name="pages">
    <fo:repeatable-page-master-alternatives>
      <fo:conditional-page-master-reference page-position="first" master-reference="first-page"/>
      <fo:conditional-page-master-reference master-reference="other-page"/>
    </fo:repeatable-page-master-alternatives>
  </fo:page-sequence-master>	  		
</fo:layout-master-set>

<fo:page-sequence master-reference="pages">
  <fo:static-content flow-name="xsl-region-before">
    <fo:block>
      <xsl:call-template name="layout-header"/>
    </fo:block>
  </fo:static-content>
  <fo:static-content flow-name="xsl-region-after">
    <fo:block>
      <xsl:call-template name="page_number"/>
        <!--<xsl:call-template name="layout-footer"/>-->
      </fo:block>
    </fo:static-content>
  <fo:flow flow-name="xsl-region-body">
    <fo:block>
      <xsl:call-template name="layout-address"/>
      <xsl:call-template name="layout-body"/>
      <xsl:call-template name="layout-cc"/>
    </fo:block>
  </fo:flow>
</fo:page-sequence>
```