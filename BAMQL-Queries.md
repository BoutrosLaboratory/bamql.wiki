
<H1>bamql_queries</H1>

BAMQL filters SAM or BAM files using a simple query language that is more expressive than the
<B>view</B>

options available in
<B><A HREF="/cgi-bin/man/man2html?1+samtools">samtools</A></B>(1).

<P>
The language consists of logical connectives, specifically and, or, not, and a ternary if, and predicates that match properties of the read. Expressions may be grouped using parentheses.
<P>
<A NAME="lbAB">&nbsp;</A>
<H2>LOGICAL CONNECTIVES</H2>

The logical connectives are presented in order from lowest precedence to highest precedence.
<P>
<A NAME="lbAC">&nbsp;</A>
<H3>TERNARY IF</H3>

cond <B>then</B> then_expression <B>else</B> else_expression
<P>
If <I>cond</I> is satisfied, this expression will only be satisfied if <I>then_expression</I> is satisfied. If <I>cond</I> is not satisfied, then this expression will only be satisfied if <I>else_expression</I> is satisfied.
<P>
<A NAME="lbAD">&nbsp;</A>
<H3>DISJUNCTION (OR)</H3>

expr <B>|</B> expr
<P>
Is satisfied if at least one operand is satisfied.
<P>
<A NAME="lbAE">&nbsp;</A>
<H3>EXCLUSIVE DISJUNCTION (XOR)</H3>

expr <B>^</B> expr
<P>
Is satisfied if exactly one operand is satisfied, but not both.
<P>
<A NAME="lbAF">&nbsp;</A>
<H3>CONJUNCTION (AND)</H3>

expr <B>&amp;</B> expr
<P>
Is satisfied only if both operands are satisfied.
<P>
<A NAME="lbAG">&nbsp;</A>
<H3>NEGATION (NOT)</H3>

<B>!</B> expr
<P>
Is satisfied if <I>expr</I> is not satisfied.
<P>
<A NAME="lbAH">&nbsp;</A>
<H2>PREDICATES</H2>

The predicates are grouped based on function.
<P>
<A NAME="lbAI">&nbsp;</A>
<H3>BAM FLAGS</H3>

These predicates match the sequences in the BAM file. For more details, see
<B><A HREF="/cgi-bin/man/man2html?5+sam">sam</A></B>(5).

<P>
<B>paired?</B>

<P>
The read is paired in sequencing.
<P>
<B>proper_pair?</B>

<P>
The read is mapped in a proper pair; that is, the aligner thought the insert size implied by the paired-end reads seemed correct.
<P>
<B>unmapped?</B>

<P>
The query sequence itself is unmapped.
<P>
<B>mate_unmapped?</B>

<P>
The mate is unmapped.
<P>
<B>mapped_to_reverse?</B>

<P>
The read is mapped to the reverse strand.
<P>
<B>mate_mapped_to_reverse?</B>

<P>
The read's mate is mapped to the reverse strand.
<P>
<B>raw_flag(</B><I>number</I><B>)</B>
<P>
If numeric BAM flags have been burned into your brain, you can check them directly by specfiying <I>number</I>.
<P>
<B>read1?</B>

<P>
The read is the first read in a pair.
<P>
<B>read2?</B>

<P>
The read is the second read in a pair.
<P>
<B>secondary?</B>

<P>
The alignment is not primary.
<P>
<B>failed_qc?</B>

<P>
The read fails platform/vendor quality checks.
<P>
<B>duplicate?</B>

<P>
The read is either a PCR or an optical duplicate. That is, another read with the same sequence occurs at exactly the same position in the reference genome.
<P>
<B>supplementary?</B>

<P>
The alignment is supplementary.
<P>
<A NAME="lbAJ">&nbsp;</A>
<H3>MAPPING INFORMATION</H3>

<B>chr(</B>glob<B>)</B>
<P>
Matches the chromosome name to which the read is mapped. Chromosome names should not start with <B>chr</B>, as that will be automatically checked. Moreover, some human chromosome have differing names, so both are checked. The known rules are:
<P>
X == 23
<BR>

Y == 24
<BR>

MT == M == 25
<P>
<P>
Also, case is ignored. Additionally, the chromosome is matched using wildcards from 
<B><A HREF="/cgi-bin/man/man2html?7+glob">glob</A></B>(7).

<P>
<B>mapping_quality(</B>probability<B>)</B>
<P>
Matches the read if the probability of error is less than <I>probability</I>. The mapping quality is approximated in the SAM format, so this will be imperfect. For clarity, setting the probability to 0 will be so stringent as to reject all reads, while setting it to 1 will be so liberal as to accept all reads.
<P>
<B>mate_chr(</B>glob<B>)</B>
<P>
This works identically to <B>chr</B>, but on the chromosome of the mate pair, if one exists. If the mate is unmapped, this returns false.
<P>
<B>split_pair?</B>
<P>
Checks if both the reads in a mate pair are mapped, but to different chromosomes.
<P>
<A NAME="lbAK">&nbsp;</A>
<H3>OTHER READ INFORMATION</H3>

<B>read_group(</B>glob<B>)</B>
<P>
Matches the read group, if specified in the input. The read group may be specified using
<B><A HREF="/cgi-bin/man/man2html?7+glob">glob</A></B>(7)

to match multiple read groups. 
<P>
<B>aux_char(</B>code<B>, </B>value<B>)</B>
<BR>

<B>aux_dbl(</B>code<B>, </B>value<B>)</B>
<BR>

<B>aux_int(</B>code<B>, </B>value<B>)</B>
<BR>

<B>aux_str(</B>code<B>, </B>value<B>)</B>
<P>
Matches a piece of auxiliary data, if specified in the input. The <I>code</I> is the two symbol identifier for the auxilary format. The <I>value</I> must be a single character, float point number, integral numer, or
<B><A HREF="/cgi-bin/man/man2html?7+glob">glob</A></B>(7)

for <B>aux_char</B>, <B>aux_dbl</B>, <B>aux_int</B>, and <B>aux_str</B>, respectively. 
<P>
<A NAME="lbAL">&nbsp;</A>
<H3>POSITION</H3>

All of the position operations are inclusive: that means they take any reads with nucleotides in the desired range. This means that the start or end of a read can extend beyond the desired positions. BAM files allow reads to have position information while still being marked as unmapped. This operations ignore the official mapping status, and work solely on the position information. If this is undesirable, combine with <B>&amp; !unmapped?</B>. Occasionally, the aligner produces reads which have a position, but no detailed mapping information (<I>i.e.</I>, no CIGAR string). In this case, the end position of the read is assumed to be mapped with no insertions or deletions.
<P>
<B>after(</B>position<B>)</B>
<P>
Matches all sequences that cover the specified position or any higher position (more <I>q</I>-ward on the chromosome).
<P>
<B>before(</B>position<B>)</B>
<P>
Matches all sequences that cover the specified position or any lower position (more <I>p</I>-ward on the chromosome).
<P>
<B>position(</B>start<B>,</B> end<B>)</B>
<P>
Matches all sequences that cover the range of position from <I>start</I> to <I>end</I>.
<P>
<A NAME="lbAM">&nbsp;</A>
<H3>SEQUENCE</H3>

<B>nt(</B>position<B>,</B> n<B>)</B>
<P>
Matches a read has nucleotide <I>n</I> at the provided position, relative to the chromosome. The nucleotide can be any IUPAC-style base (ACGTU, KMYR, BDHV, and N). The match is degenerate; that is, if the nucleotide specified is N, any base will match. It will reject unmapped reads and reads which do not contain the required position.
<P>
<B>nt_exact(</B>position<B>,</B> n<B>)</B>
<P>
Matches a read has nucleotide <I>n</I> at the provided position, relative to the chromosome. The nucleotide can be any IUPAC-style base (ACGTU, KMYR, BDHV, and N). The match is exact; that is, if the nucleotide specified is N, the base in the read must be N too. It will reject unmapped reads and reads which do not contain the required position.
<P>
<A NAME="lbAN">&nbsp;</A>
<H3>MISCELLANEOUS</H3>

<P>
<B>header ~ /</B><I>regex</I><B>/</B>
<P>
Matches a PERL-compatible regular expression agains the read's header. For details, see
<B><A HREF="/cgi-bin/man/man2html?3+pcrepattern">pcrepattern</A></B>(3).

<P>
<B>true</B>

<P>
Always satisfied.
<P>
<B>false</B>

<P>
Never satisfied.
<P>
<B>random(</B>probability<B>)</B>
<P>
This chooses a uniform pseudo-random variable and is satisfied with frequency <I>probability</I>. This can be used to provide a random sub-sample of reads. The probability must be between 0 and 1 and can be specified using scientific notation. The random number chosen is selected using
<B><A HREF="/cgi-bin/man/man2html?3+drand48">drand48</A></B>(3)

if one is inclined to care about such things.
<P>
<A NAME="lbAO">&nbsp;</A>
<H2>EXAMPLES</H2>

<P>
Match sequences on chromosome 7 which are from the read group labelled <B>RUN3</B>:
<P>
<B><A HREF="/cgi-bin/man/man2html?7+chr">chr</A>(7) &amp; read_group(RUN3)</B>

<P>
Sub-sample mitochondrial reads and all the reads that have matched to chromosomes starting with <B>ug</B>.
<P>
<B>chr(M) &amp; random(0.2) | chr(ug*)</B>

<P>

