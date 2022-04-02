### 1、convert.py
```
 def parse(self, page_indexes=None, kwargs:dict=None):
        """Parse pages in specified ``page_indexes``.

        Args:
            page_indexes (list, optional): Pages to parse. Defaults to None, the entire pages.
            kwargs (dict, optional): Configuration parameters. Defaults to None.

        Returns:
            Converter: self
        """        
        indexes = page_indexes if page_indexes else range(len(self._pages))
        num_pages = len(indexes)
        for i, idx in enumerate(indexes, start=1):
            print(f'\rParsing Page {idx+1}: {i}/{num_pages}...', end='', flush=True)
            if kwargs.get('debug', False):
                self._pages[idx].parse(kwargs)
            else:
                try:
                    self._pages[idx].parse(kwargs)
                except Exception as e:
                    print(f'\nIgnore page due to error: {e}', flush=True)

        return self
```
###2、Page.py
page.parse()
### 3、处理shapes
```
  @debug_plot('Source Paths')
    def _preprocess_shapes(self, raw):
        '''Identify iso-oriented paths and convert vector graphic paths to pixmap.'''
        # extract paths ed by `page.getDrawings()`
        raw_paths = self.fitz_page.getDrawings()

        # iso-oriented paths to shapes
        paths = Paths(parent=self).restore(raw_paths)
        shapes, iso_areas, exist_svg =** paths.to_shapes(self.settings['curve_path_ratio'])**
        raw['shapes'] = shapes

        # vector graphics (curved paths in general) to images
        if exist_svg:
            excluding_areas = iso_areas
            excluding_areas.extend([block['bbox'] for block in raw['blocks'] if block['type']==1]) # normal images
            images = ImagesExtractor.extract_vector_graphics(
                self.fitz_page, excluding_areas, self.settings['clip_image_res_ratio'])
            raw['blocks'].extend(images)

        # Hyperlink is considered as a Shape
        hyperlinks = self._preprocess_hyperlinks(self.fitz_page)
        raw['shapes'].extend(hyperlinks)

        return paths
```