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

 public void updateColspan(TableInfo tableInfo) {
        int maxColumn = tableInfo.getMaxColumn();
        List<TableRow> rows = tableInfo.getRows();

        //主要用于跨行的表格
        List<TableCell> reused = new ArrayList<>();

        for (int rowIdx = 0; rowIdx < rows.size(); rowIdx++) {
            int currentIdx = rowIdx;
            reused.removeIf(cell -> cell.getEndRow() < currentIdx);
            TableRow row = rows.get(rowIdx);
            List<TableCell> cells = row.getCells();
            reused.removeIf(k -> k.getEndRow() < currentIdx);
            if (cells.size() == maxColumn) {
                for (int colIdx = 0; colIdx < cells.size(); colIdx++) {
                    TableCell cell = cells.get(colIdx);
                    cell.setStartCol(colIdx);
                    cell.setEndCol(colIdx);
                    if (cell.getRowspan() > 1) {
                        reused.add(cell);
                    }
                }

            } else {
                List<TableCell> orderByColumns = reused.stream().sorted(Comparator.comparing(TableCell::getStartCol)).collect(Collectors.toList());
                updateStartColumn(orderByColumns, cells, maxColumn);
                cells.forEach(k -> {
                    if (k.getRowspan() > 1) reused.add(k);
                });
            }


        }


    }

    /**
     * @param orderResuedByColumns 0-1  3-3
     * @param cells
     * @return
     */

    private void updateStartColumn(List<TableCell> orderResuedByColumns, List<TableCell> cells, int maxColumn) {
        List<Integer> alreadyUsedColumn = new ArrayList<>();
        for (TableCell orderResuedByColumn : orderResuedByColumns) {
            int startIdx = orderResuedByColumn.getStartCol();
            while (startIdx <= orderResuedByColumn.getEndCol()) {
                alreadyUsedColumn.add(startIdx);
                startIdx++;
            }
        }
        List<Integer> allColumnIdxs = IntStream.range(0, maxColumn).boxed().collect(Collectors.toList());
        allColumnIdxs.removeAll(alreadyUsedColumn);

        for (TableCell cell : cells) {
            if (allColumnIdxs.size() < 1) {
                logger.error("wrong happened.");
                break;
            }
            Integer startColumnIdx = allColumnIdxs.get(0);
            cell.setStartCol(startColumnIdx);
            cell.setEndCol(startColumnIdx + cell.getColspan() - 1);

            while (startColumnIdx <= cell.getEndCol()) {
                allColumnIdxs.remove(Integer.valueOf(startColumnIdx));
                startColumnIdx++;
            }

        }
    }





```