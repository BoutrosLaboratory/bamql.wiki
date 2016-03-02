
<A NAME="lbAB">&nbsp;</A>
<H2>NAME </H2>

bamql - Filter SAM/BAM files easily
<A NAME="lbAC">&nbsp;</A>
<H2>SYNOPSIS</H2>

<code><B>bamql</B> [<B>-b</B>] [<B>-I</B>] [<B>-o </B><I>accepted_output.bam</I>] [<B>-O </B><I>rejected_output.bam</I>] <B>-f </B><I>input.bam </I>{<B>-q </B><I>query.bamql </I>|<I> query</I>}</code>

<A NAME="lbAD">&nbsp;</A>
<H2>DESCRIPTION</H2>

BAMQL filters SAM or BAM files using a simple query language that is more expressive than the
<B>view</B> options available in <B><A HREF="/cgi-bin/man/man2html?1+samtools">samtools</A></B>(1).
The query language is described in <B><A HREF="/cgi-bin/man/man2html?7+bamql_queries">bamql_queries</A></B>(7).

<P>
<A NAME="lbAE">&nbsp;</A>
<H2>OPTIONS</H2>

<DL COMPACT>
<DT><code>-b</code><DD>
Opens the input as BAM format, rather than SAM format.
<DT><code>-f input.bam</code><DD>
The input BAM file.
<DT><code>-I</code><DD>
Ignore the index, if present. BAM files can be indexed, allowing more efficient searching of the file. If an index is found, it will be automatically used. This switch ignore the index even if it is present; it makes no difference if it is not.
<DT><code>-o accepted_output.bam</code><DD>
Any reads which are accepted by the query, that is, for which the query is true, will be placed in this file. If omitted, the number of queries will be tallied, but discarded
<DT><code>-O rejected_output.bam</code><DD>
Any reads which are rejected by the query, that is, for which the query is false, will be placed in this file. If omitted, the number of queries will be tallied, but discarded
<DT><code>-q query.bamql</code><DD>
Read the query from a file. This allows the query to be put in a file with a first line of <B>#!/usr/bin/bamql -q</B> such that it can be invoked from the shell.
<P>
</DL>
<A NAME="lbAF">&nbsp;</A>
<H2>EXAMPLE</H2>

This extracts all the reads on chromosome 7:
<P>
<B>`bamql -o chromo7.bam -b -f genome.bam '<A HREF="/cgi-bin/man/man2html?7+chr">chr</A>(7)'`</B>

<P>
<A NAME="lbAG">&nbsp;</A>
<H2>SEE ALSO</H2>

<B><A HREF="/cgi-bin/man/man2html?1+bamql-chain">bamql-chain</A></B>(1),

<B><A HREF="/cgi-bin/man/man2html?1+bamql-compile">bamql-compile</A></B>(1),

<B><A HREF="/cgi-bin/man/man2html?7+bamql_queries">bamql_queries</A></B>(7),

<B><A HREF="/cgi-bin/man/man2html?1+samtools">samtools</A></B>(1).

<P>

</BODY>
</HTML>
