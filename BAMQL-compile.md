
<H2>NAME </H2>

bamql-compile - Compile BAMQL queries to object code.
<A NAME="lbAC">&nbsp;</A>
<H2>SYNOPSIS</H2>

<code><B>bamql-compile</B>[<B>-d</B>] [<B>-g</B>] [<B>-o </B><I>output.o</I>] [<B>-H </B><I>output.h</I>] <I> queryfile.bamql </I></code>

<A NAME="lbAD">&nbsp;</A>
<H2>DESCRIPTION</H2>
BAMQL filters SAM or BAM files using a simple query language that is more expressive than the <B>view</B> options available in <B>samtools</B>.

The query language is described in <B>bamql_queries</B>.

<P>
This compiler allows generating object code usable from C or C++ to perform the same filtering as a query. The generated code follows C convections, to match <B>HTSLib</B> which also must be included. On standard output, a sample header file will be generated.
<P>
To make use of this function,
<OL>
<LI>Write a file containing queries that should be available to the C/C++ program.</LI>
<LI>Compile the query file.</LI>
<LI>Write a C program that uses <B>HTSLib</B> to open a BAM/SAM file and the selected reads and the header file generated.</LI>
<LI>Compile the C program as usual.</LI>
<LI>Link, including the generated object code from the second step, all the object code from the C program, and appropriate flags for the <B>HTSLib</B> library. </LI>
</OL>
<P>

<A NAME="lbAE">&nbsp;</A>
<H2>OPTIONS</H2>

<DL COMPACT>
<code><DT>-d<DD></code>
Dump the LLVM bit-code to the console for inspection. This is only useful if the generated code is broken.
<code><DT>-g<DD></code>
Write debugging symbols to the output. This will allow a debugger to produce sensible stack traces.
<code><DT>-H output.h<DD></code>
The file containing the generated C header. It none is specified, it is the input file name, suffixed with <B>.h</B>.
<code><DT>-o output.o<DD></code>
The file containing the generated object code. It none is specified, it is the input file name, suffixed with <B>.o</B>.
<P>
</DL>
<A NAME="lbAF">&nbsp;</A>
<H2>QUERY FILE FORMAT</H2>

The query file is an optional list of external definitions:
<P>
<code><B>extern </B><I>name </I><B>;</B></code>

<P>
followed by a list of queries, in the following format:
<P>
<code><I>name </I><B>= </B><I>query </I><B>;</B></code>

<P>
Whitespace is ignored, per usual conventions. The correspoding C function will be exported as <I>name</I>, so this must be a valid C function name.
<P>
Queries can make use of previously defined queries. For example:
<P>
<code><B>a = paired? &amp; <A HREF="/cgi-bin/man/man2html?1+chr">chr</A>(1);</B></code>
<BR>
<code><B>b = a &amp; nt(50, A);</B></code>
<P>
