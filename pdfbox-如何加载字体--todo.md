`
"main@1" prio=5 tid=0x1 nid=NA runnable
  java.lang.Thread.State: RUNNABLE
	  at org.apache.pdfbox.pdmodel.font.CMapManager.parseCMap(CMapManager.java:77)
	  at org.apache.pdfbox.pdmodel.font.PDFont.readCMap(PDFont.java:213)
	  at org.apache.pdfbox.pdmodel.font.PDFont.loadUnicodeCmap(PDFont.java:147)
	  at org.apache.pdfbox.pdmodel.font.PDFont.<init>(PDFont.java:115)
	  at org.apache.pdfbox.pdmodel.font.PDType0Font.<init>(PDType0Font.java:180)
	  at org.apache.pdfbox.pdmodel.font.PDFontFactory.createFont(PDFontFactory.java:97)
	  at org.apache.pdfbox.pdmodel.PDResources.getFont(PDResources.java:146)
	  at org.apache.pdfbox.contentstream.operator.text.SetFontAndSize.process(SetFontAndSize.java:66)
	  at org.apache.pdfbox.contentstream.PDFStreamEngine.processOperator(PDFStreamEngine.java:933)
	  at org.apache.pdfbox.contentstream.PDFStreamEngine.processStreamOperators(PDFStreamEngine.java:515)
	  at org.apache.pdfbox.contentstream.PDFStreamEngine.processStream(PDFStreamEngine.java:489)
	  at org.apache.pdfbox.contentstream.PDFStreamEngine.processPage(PDFStreamEngine.java:156)
	  at org.apache.pdfbox.text.LegacyPDFStreamEngine.processPage(LegacyPDFStreamEngine.java:144)
	  at org.apache.pdfbox.text.PDFTextStripper.processPage(PDFTextStripper.java:397)
	  at org.apache.pdfbox.text.PDFTextStripper.processPages(PDFTextStripper.java:325)
	  at org.apache.pdfbox.text.PDFTextStripper.writeText(PDFTextStripper.java:272)
`	