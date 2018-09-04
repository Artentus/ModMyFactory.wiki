**FMP file format**  
&nbsp;&nbsp;&nbsp;&nbsp;[Format specifications](#format-specifications)  
&nbsp;&nbsp;&nbsp;&nbsp;[FMPA format](#fmpa-format)  

***

The FMP (**F**actorio **M**od **P**ack) file format is used to share Modpacks.  
So far there have been two revisions of the format. This article will only focus on revision 2, which is supported starting from ModMyFactory version 1.6 onwards. Revision 1 is deemed obsolete and can only still be imported for compatibility reasons but no longer exported.

### Format specifications
***

A FMP file is a simple JSON file that is readable from any common JSON serializer. I am using [Json.NET](https://www.newtonsoft.com/json).

At the top level is an object of type `ExportTemplate`

### FMPA format
***