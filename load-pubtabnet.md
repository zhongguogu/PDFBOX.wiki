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
 public static String outputTable(TableInfo table) {
        StringBuilder builder = new StringBuilder();
        //builder.append("<table border='1' style=\"margin-left: ").append(this.queryStartXPercent()).append("%; width:").append(this.queryWidthPercent()).append("%\" >").append('\n');
        builder.append("<table border='1' style=\"margin: 0 auto;").append(" width:").append(100).append("%\" >").append('\n');


        List<TableRow> header = table.getRows().stream().filter(tableRow -> tableRow.getType() == TABLE_HEADER_ROW).collect(Collectors.toList());
        List<TableRow> body = table.getRows().stream().filter(tableRow -> tableRow.getType() != TABLE_HEADER_ROW).collect(Collectors.toList());
        builder.append(HEADER_START);
        header.forEach(row -> {
            outputRow(builder, row);
        });
        builder.append(HEADER_END);
        builder.append(BODY_START);
        body.forEach(row -> {
            outputRow(builder, row);
        });
        builder.append(BODY_END);

        // to make new line between table and table or table and line.
        builder.append("</table>").append('\n').append("<p></p>").append('\n');
        return builder.toString();
    }

    private static void outputRow(StringBuilder builder, TableRow row) {
        builder.append("<tr>").append('\n');
        row.getCells().forEach(cell -> {

            builder.append("<td");
            builder.append((cell.getColspan() != 1) ? " colspan='" + cell.getColspan() + "' " : "");
            builder.append((cell.getRowspan() != 1) ? " rowspan='" + cell.getRowspan() + "' " : "");

            builder.append(">");

            builder.append(cell.getText()).append("</td>");
        });
        builder.append('\n').append("</tr>").append('\n');
    }

    public static void main(String[] args) {

        LoadJsonUtil util = new LoadJsonUtil();
        // util.parsePubTabModel("C:\\Users\\zhongguo.gu\\Desktop\\PMC3496133_002_00.png.jsonl");
        objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        if (args == null || args.length == 0) {
            logger.warn("input is empty,you should input json absolute path.");
            return;
        }
        File jsonFile = new File(args[0]);

        if (!jsonFile.exists()) {
            logger.warn("json file {} is not exit.", args[0]);
            return;
        }
        String outputDir = args.length > 1 ? args[1] : jsonFile.getParent();
        util.parseAllIterator(args[0], outputDir);
        //util.parseExample();
    }




```