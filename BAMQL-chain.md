
<H2>NAME </H2>

bamql - Filter SAM/BAM files easily through a chain of filters
<A NAME="lbAC">&nbsp;</A>
<H2>SYNOPSIS</H2>

<code><B>bamql-chain </B>[<B>-b</B>] [<B>-c </B><I>method</I>] [<B>-I</B>] [<B>-f </B><I>input.bam</I>]<I> query1 </I><I>output1.bam </I><I>query2 </I><I>output2.bam</I></code>

<A NAME="lbAD">&nbsp;</A>
<H2>DESCRIPTION</H2>

BAMQL filters SAM or BAM files using a simple query language that is more expressive than the
<B>view </B>options available in<B> samtools </B>.

The query language is described in<B> bamql_queries </B>.

<P>
Unlike <B> bamql </B>(1),this sends each read down a collection of queries, either in parallel, the default, or in another configuration using the <B>-c</B> option.
<P>
If the output of a particular query is uninteresting, it can be discarded by specifying <B>  -  </B> for the output file name.
<P>
<A NAME="lbAE">&nbsp;</A>
<H2>OPTIONS</H2>

<DL COMPACT>
<code><DT>-b<DD></code>
Opens the input as BAM format, rather than SAM format.
<code><DT>-c method<DD></code>
Arrange the queries. See <B>CHAINING</B> for details.
<code><DT>-f input.bam<DD></code>
The input BAM file.
<code><DT>-I<DD></code>
Ignore the index, if present. BAM files can be indexed, allowing more efficient searching of the file. If an index is found, it will be automatically used. This switch ignore the index even if it is present; it makes no difference if it is not.
<P>
</DL>
<A NAME="lbAF">&nbsp;</A>
<H2>CHAINING</H2>

Chains of queries can be put into several configurations.
<P>
<DL COMPACT>
<DT><B>parallel</B>

<DD>
This is the default. Each read is independently given to all queries.
<DT><B>series</B>

<DD>
A read is given to the first query. If it passes the query, it is saved and only then, passed to the next query.
<DT><B>shuttle</B>

<DD>
A read is given to the first query. If it passes the query, it is saved and processing stops. If it fails, it is passed to the next query.
<P>
</DL>
<A NAME="lbAG">&nbsp;</A>
<H2>EXAMPLE</H2>

This extracts all the reads on chromosome 7 and all the paired reads:
<P>
<code><B>bamql-chain -b -f genome.bam '<A HREF="/cgi-bin/man/man2html?7+chr">chr</A>(7)' chromo7.bam 'paired?' paired.bam</B></code>

<P>
This extracts all the reads on chromosome 7 and all the paired reads on chromosome 7:
<P>
<code><B>bamql-chain -b -f genome.bam -c series '<A HREF="/cgi-bin/man/man2html?7+chr">chr</A>(7)' chromo7.bam 'paired?' chromo7_paired.bam</B></code>

<P>
This extracts all the reads on chromosome 7 and all the paired reads that are on other chromosomes:
<P>
<code><B>bamql-chain -b -f genome.bam -c shuttle '<A HREF="/cgi-bin/man/man2html?7+chr">chr</A>(7)' chromo7.bam 'paired?' paired_except_chr7.bam</B></code>