#!/usr/local/bin/perl

use CGI;
use CGI::Carp qw/ fatalsToBrowser /;

require './init.cgi';

my $script = $ENV{'SCRIPT_NAME'};

my $q = new CGI;

my $name  = $q->param('NAME');
my $email = $q->param('ADDRESS');
my $title = $q->param('SUBJECT');
my $body  = $q->param('MESSAGE');

my $logfile = "log.txt";

if(!$ENV{CONTENT_LENGTH}){
    &printHTML;
}
else{

    if($name eq ""){
        $name = "名無しの権兵衛";
    }

    if($title eq "" || $body eq ""){
        &printHTMLnotValid;
    }
    else{
        &saveLog;
        &printHTML;
    }
}

sub saveLog{
open(LDG, ">>$logfile") || &printError;

    printf LDG "%s,%s,%s,%s,%s\n",
    &getTime,$name,$email,$title,$body;
    close(LDG);
}

sub getLog{

    my $ret = "";

    open(LDG, "$logfile") || return "";

    my @lines = <LDG>;

    close(LDG);

    foreach my $line (reverse @lines){

        chomp($line);

        my($time,$name,$address,$subject,$message)
            = split(/,/,$line);

        $ret .= "<hr>\n";

        $ret .= "<font size=\"+1\" color=\"$title_color\">";
        $ret .= "<b>$subject</b>";
        $ret .= "</font>\n";

        if($address eq ""){

            $ret .= "名前:";
            $ret .= "<b>";
            $ret .= "<font color=\"$nomail_color\">";
            $ret .= "$name";
            $ret .= "</font>";
            $ret .= "</b>";
        }
        else{

            $ret .= "名前:";
            $ret .= "<b>";
            $ret .= "<a href=\"mailto:$address\">";
            $ret .= "$name";
            $ret .= "</a>";
            $ret .= "</b>";
        }

        $ret .= "$time<br>\n";

        $ret .= "<p>$message</p><br>\n";
    }

    $ret .= "<hr><b>投稿数: "
          . scalar(@lines)
          . "</b>";
          
    return $ret;
}


sub getForm{

    my $ret = << "EOL";

<form method="post" action="$script">

<table border="0">

<tr>
<td valign="top" align="right">名前:</td>
<td align="left">
<input name="NAME" size="50" maxlength="50">
</td>
</tr>

<tr>
<td valign="top" align="right">E-Mail:</td>
<td align="left">
<input name="ADDRESS" size="50" maxlength="50">
</td>
</tr>

<tr>
<td valign="top" align="right">タイトル:</td>
<td align="left">
<input name="SUBJECT" size="50" maxlength="50">
</td>
</tr>

<tr>
<td valign="top" align="right">内容:</td>
<td align="left">
<textarea name="MESSAGE" rows="5" cols="60"></textarea>
</td>
</tr>

</table>

<input type="submit" value="送信">
<input type="reset" value="リセット">

</form>

EOL

    return $ret;
}

sub printError{

print << 'EOL';
Content-type: text/html

<html>

<head>
<meta http-equiv="Content-type"
content="text/html; charset=UTF-8">

<title>WARNING!!</title>

</head>

<body>

<font size="6" color="#FF0000">
CGIエラー
</font>

</body>

</html>
EOL

die "$!";
}

sub getTime{

    my($sec,$min,$hour,$mday,$mon,$year,$wday,$yday,$isdst) = localtime(time);

    return sprintf(
        "%d年%02d月%02d日 %02d時%02d分",
        $year + 1900,
        $mon + 1,
        $mday,
        $hour,
        $min
    );
}

sub printHTML{

print << "EOL";
Content-type: text/html

<html>

<head>
<meta http-equiv="Content-type"
content="text/html; charset=UTF-8">

<title>ネットワークデザイン専門演習サンプルBBS</title>

</head>

<body bgcolor="$bg_color" link="$mail_color">

<font color="$font_color">

<center>
<h1>ネットワークデザイン専門演習サンプルBBS</h1>
</center>

@{[getForm()]}

@{[getLog()]}

<hr>

<font size="2">
<div align="right">
ネットワークデザイン専門演習サンプルBBS
</div>
</font>

</font>

</body>

</html>
EOL

}

sub printHTMLnotValid{

print << 'EOL';
Content-type: text/html

<html>

<head>
<meta http-equiv="Content-type"
content="text/html; charset=UTF-8">

<title>Warning!!</title>

</head>

<body bgcolor="#808080">

<font size="6" color="#FF0000">
タイトルと内容を入力して下さい。
</font>

</body>

</html>
EOL

}
