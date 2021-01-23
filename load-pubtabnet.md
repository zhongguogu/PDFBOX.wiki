```
 private static final String HEADER_START = "<thead>";
    private static final String HEADER_END = "</thead>";

    private static final String BODY_START = "<tbody>";
    private static final String BODY_END = "</tbody>";

    private static final String ROW_START = "<tr>";
    private static final String ROW_END = "</tr>";

    private static final String COLUMN_START = "<td";
    private static final String COLUMN_END = "</td>";

    private static final int TABLE_HEADER_ROW = 0;

    private static final int TABLE_BODY_ROW = 1;

 public void parse(PubTableNetModel pubTableNetModel, String ouputPath) {
        HtmlContent html = pubTableNetModel.getHtml();

        List<HtmlCell> htmlCells = html.getCells();
        StructureContent structure = html.getStructure();
        List<String> tokens = structure.getTokens();
        TableRow current = null;
        TableCell currentCell = null;
        TableInfo tableInfo = new TableInfo();
        int cellIdx = 0;
        int rowIdx = 0;
        int maxColumn = 0;
        /**
         * header =
         */
        int rowType = TABLE_BODY_ROW;

        for (int idx = 0; idx < tokens.size(); idx++) {
            String token = tokens.get(idx);
            if (HEADER_START.equals(token)) {
                rowType = TABLE_HEADER_ROW;
            } else if (BODY_START.equals(token)) {
                rowType = TABLE_BODY_ROW;
            } else if (ROW_START.equals(token)) {
                current = new TableRow(rowIdx);
                current.setType(rowType);
            } else if (token.startsWith(COLUMN_START)) {
                currentCell = new TableCell();
                currentCell.setId(cellIdx);
                List<String> tempTokens = htmlCells.get(cellIdx).getTokens();

                String text = tempTokens.stream().collect(Collectors.joining());
                currentCell.setText(text);
                currentCell.setRange(htmlCells.get(cellIdx).getBbox());
                currentCell.setStartRow(rowIdx);
                currentCell.setEndRow(rowIdx);
            } else if (COLUMN_END.equals(token)) {
                current.addCell(currentCell);
                cellIdx++;
                currentCell = null;
            } else if (ROW_END.equals(token)) {
                tableInfo.addRow(current);
                rowIdx++;
                maxColumn = Math.max(maxColumn, current.getCells().size());
                current = null;
            } else if (token.contains("colspan")) {
                String[] split = token.split("=");
                String span = split[1].trim().replace("\"", "");
                if (split.length == 2 && NumberUtils.isDigits(span)) {
                    currentCell.setColspan(Integer.parseInt(span));
                }
            } else if (token.contains("rowspan")) {
                String[] split = token.split("=");
                String span = split[1].trim().replace("\"", "");
                if (split.length == 2 && NumberUtils.isDigits(span)) {
                    currentCell.setRowspan(Integer.parseInt(span));
                    currentCell.setStartRow(rowIdx);
                    currentCell.setEndRow(rowIdx + Integer.parseInt(span) - 1);
                }

            }
        }
        tableInfo.setMaxColumn(maxColumn);
        updateColspan(tableInfo);
        updateParentId(tableInfo);
        //updateLeftParentId(tableInfo);
        
        String s = outputTable(tableInfo);
        try {
            String s1 = objectMapper.writerWithDefaultPrettyPrinter().writeValueAsString(tableInfo);
            File file = new File(ouputPath);
            if (!file.exists()) {
                file.mkdirs();
            }
            FileUtils.writeStringToFile(new File(ouputPath + File.separator + pubTableNetModel.getSplit() + File.separator + pubTableNetModel.getFileName() + ".html"), s);
            FileUtils.writeStringToFile(new File(ouputPath + File.separator + pubTableNetModel.getSplit() + File.separator + pubTableNetModel.getFileName() + ".json"), s1);
            logger.info("parse file {} successfully.", pubTableNetModel.getFileName());
        } catch (Exception e) {
            logger.error("failed. ", e);
        }

    }





```