# Administrivia

* Roll call: (see attendee list)

# Agenda and notes

## Welcome and introductions / agenda review

  * Round table, introductions
    * Users and impelementors both
    * Some reports of success, some of failure
    * Learning curve is steep; documentation is lacking

## Where are we, where are we going?

  * Norm waffles on about the course of the WG.
  * The W3C WG has close down
  * There is a W3C Community Group but it has not
    seen a lot of activity (yet?)
  * There is a WG note from July 2016, but it’s the
    December 2015 draft, before the WG shifted to
    thinking of an entirely new syntax
  * Hypothesis: *this* group of people would be most
    interested in an XProc v.next that was still
    XML but fixed the most egregious problems.
    * Some support for this hypothesis
    * If XProc 1.0 didn’t exist, I’d prefer the direction
      of XProc 2.0.
      * Some support for the non-XML syntax
      * Given that 1.0 does exist, and the XML syntax
        exists; incremental improvements seem best.
    * A lot of support for the XML syntax; can be
      processed by XML tools
  * Norm mutters about the size of the XML community
    vs the broader developer community
    * The major use of XProc today is publishing
      toolchains: if you’re going to focus on a problem,
      that’s a problem to focus on
      * The trajectory of that problem is XML today;
        unclear what it will be in the future
      * Note: W3C and IDPF have agreed to merge
        to work jointly on EPUB
      * Thinking about XProc 1.1 as servicing that
        community would serve as a good focus
    * Doing 2.0 is a very large risk; no gaurantee
      of a community. The 1.1 effort has a much nearer
      term community.
    * ACTION: Norm to rename Github repository back to
      “specification” (from archived-specification) so all
       of the issue links work again. #facepalm
     * ACTION: Norm will take the last XML draft from
       the xproc20 branch and use it as the basis of a new
       xproc11 branch.
     * Group gazes at http://xproc.github.io/archived-specification/langspec/xproc20/head/xproc20/

## Where’s the pain?
    * Poor support for text/binary documents
      * JSON, CSV, JPG, ZIP, etc.
      * Support on p:document, for example
      * Extracting binaries from ZIP files
    * Variables/parameters as nodes
      * With types (as=)
      * Variables anywhere
    * Attribute value templates
      * Can href on p:document be an AVT?
    * Text value templates?
    * Being able to import XSLT/XQuery functions
    * Handling base URIs of documents
      * Often have to manually set the base URIs
    * Output port for validation results
      * XML Schema/RELAX NG “reports” of validation
    * Sequence of steps with multiple input and output
      ports cannot be bound with default readable port
      * Perhaps content-type specific ports?
    * Can we support JSON more directly/interoperably
    * cx:depends extension should be standardized
    * cx:message extension should be standardized
    * cx:eval extension should be standardized
    * Random syntactic simplifications
      * <p:input port="source" href="test.xml"/>
      * <p:input port="source" step="fred" port="secondary"/>
    * Make exproc: steps standard?
    * Solve interop issue for exproc steps
    * Extend p:unzip so that it can write to disk
    * Properties/metadata co-pipe
    * Can we get serialization information about
      secondary outputs from XSLT
      * Missing Saxonica API?
      * Provide option to have secondary outputs
        actually be written to disk
    


## XProc interop
## Thinking about semantics: a dataflow VM?
    * Henry’s semantics work was about the 2.0 work.
      To the extent that we’ve refocused on 1.1, it’s
      less relevant
## Building a community
## Lowering the barrier to entry
## Implementor reports, V.next initiatives?
    * What should we fix in 1.1
    * What about XQuery/XSLT 3.x
    * What about XSLT 3.x streaming
## Thoughts about streaming implementations (HST)
# Any other business?

# Meeting adjourned
