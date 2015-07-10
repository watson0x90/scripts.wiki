## # Decode Gzip Base64 Strings
The following code will decode a GZIP Base64 String:

    import base64
    import zlib

    #If wanted, change data to equal sys.argv[1] and include import sys

    data = ""
    data2 = base64.b64decode(data)
    #x\x9c is needed to pass a header check
    decompressed = zlib.decompressobj().decompress('x\x9c' + data2)

    print decompressed
