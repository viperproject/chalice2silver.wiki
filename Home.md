= Chalice2Silver =

Chalice2Silver is a translator from front-end verification language
Chalice to the intermediate representation language Silver, which is
used by verification and static analysis tools, such as the symbolic
execution engine Silicon.

In comparison with the previous version, Chalice2Silver now supports the
new Silver AST library, as well as extensions to the Chalice language
that are not supported by the main branch of Chalice in Codeplex.  Note
that some old Chalice features are deprecated in the new version.

Chalice2Silver is currently under construction.  Many features are not
yet supported and/or adequately tested.

== Setup ==
General instructions (instructions for Linux can be found
[[https://bitbucket.org/viperproject/viper-linux-dev/src/tip?at=chalice|here]]):

  # Prerequisites: Make sure you have the following installed
        ** Java 8 JDK
        ** Scala 2.11
        ** SBT      
  # Clone the repository under a parent folder, from now on referred to
    as {{{%PROJECT_ROOT%}}} Name the directory {{{chalice2silver}}}
  # Clone the Silver repository in its own folder named {{{silver}}}
    under {{{%PROJECT_ROOT%}}}

==Building==
		
Use the command:
{{{
#!
sbt compile
}}}
to produce the executable jar:
{{{
#!  
%PROJECT_ROOT%/target/chalice2silver.jar
}}}
If you want a jar file that contains all the dependencies of the
project, then use the command:
{{{
#!	  
sbt assembly
}}}

==Using==

=== Running as an independent program ===

You can run Chalice2Silver via the assembled {{{*.jar}}} file using
{{{
#!
java -jar %PROJECT_ROOT%/target/chalice2silver.jar [options] [<chalice-file>] [<silver-file>]
}}}

The command line arguments are explained below:

* {{{<chalice-file>}}} The chalice source file.
* {{{<silver-file>}}} The Silver output file. If omitted, results will
  be sent to stdio.
* {{{--version}}} Display version information.
* {{{--backend <value>}}} Forward Silver AST to specified backend
  (either {{{silicon}}} or {{{carbon}}}).
* {{{--xml <value>}}} Write the verification results to the specified
  XML file. The structure of the generated XML document is similar to
  that of Boogie when run with {{{-xml}}}. Requires {{{--backend}}},
  otherwise there won't be any verification results.
* {{{--?}}} Display help.

Errors and warnings are reported at the standard error stream.
	
=== Running as a library===

To trigger a translation, use the following call:
    
{{{
#!scala

val (silProgram, messages) = new viper.chalice2silver.translation.ProgramTranslator(chaliceFilename).translate(chaliceAST)
}}}
	  
where:

* {{{silProgram: viper.silver.ast.Program}}} is the resulting SIL
  program in AST form
* {{{messages: Seq[viper.chalice2silver.ReportMessage]}}} is a
  sequence of warnings and errors produced during the translation
  process
* {{{chaliceFilename: String}}} (optional) the file name of the
  Chalice program
* {{{chaliceAST: Seq[chalice.TopLevelDecl]}}} is a Chalice AST
  produced by the Chalice parser and type checker

==Testing==

Use the command:
{{{
#!
sbt test
}}}
