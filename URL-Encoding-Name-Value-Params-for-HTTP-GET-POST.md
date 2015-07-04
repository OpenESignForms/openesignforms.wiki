<table><tr>
<td><a href="http://open.esignforms.com" alt="OpenESF logo"><img src="http://open.esignforms.com/images/OpenESignFormsLogo.gif"/></a></td>
<td>&nbsp; &nbsp; &nbsp; &nbsp; is brought to you by &nbsp; &nbsp; &nbsp; &nbsp;</td>
<td><a href="http://www.yozons.com" alt="Yozons logo"><img src="http://www.yozons.com/images/logoSmall.gif"/></a></td>
</tr></table>

# Summary of encoding name-value pairs for use in URLs and in HTTP(S) POST bodies

# URL Encoding

This is a useful tip for those who do integration with Open eSignForms.  When you post data (or add to an URL), both the parameter name and parameter value should be URL encode.

Source is from PayPal: [https://developer.paypal.com/docs/classic/api/NVPAPIOverview/](https://developer.paypal.com/docs/classic/api/NVPAPIOverview/)

Use the following methods to URL-encode or URL-decode your NVP strings:

Table 1. Encoding and decoding methods for URLs 
<table>
<tr>
<td>Language</td>
<td>&nbsp;</td>
<td>Method</td>
</tr>
<tr>
<td>ASP.NET</td>
<td>Encode</td>
<td>System.Web.HttpUtility.UrlEncode(buffer, Encoding.Default)</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>Decode</td>
<td>System.Web.HttpUtility.UrlDecode(buffer, Encoding.Default)</td>
</tr>

<tr>
<td>Classic ASP</td>
<td>Encode</td>
<td>Server.URLEncode</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>Decode</td>
<td>No built-in function. Several implementation examples are available on the Internet.</td>
</tr>

<tr>
<td>Java</td>
<td>Encode</td>
<td>java.net.URLEncoder.encode</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>Decode</td>
<td>java.net.URLDecoder.decode</td>
</tr>

<tr>
<td>PHP</td>
<td>Encode</td>
<td>urlencode()</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>Decode</td>
<td>urldecode()</td>
</tr>

<tr>
<td>ColdFusion</td>
<td>Encode</td>
<td>URLEncodedFormatstring [, charset]</td>
</tr>
<tr>
<td>&nbsp;</td>
<td>Decode</td>
<td>URLDecodeurlEncodedString[, charset])</td>
</tr>

</table>