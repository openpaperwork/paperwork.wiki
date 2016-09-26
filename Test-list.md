### Settings

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>


<tr>
  <td>When the dialog opens:<br/>
  To check: scanners correctly detected
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>


<tr>
  <td>Changing work directory:<br/>
  To check: When "Apply" is clicked, the new directory must be taken into account</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Calibration scan:
    <ul>
      <li>To check: When/while no scanner is available, the button can't be clicked</li>
      <li>To check: Animation: mouse cursor = spinner</li>
      <li>To check: Animation: scan animation</li>
      <li>To check: Once the scan is done, the previous calibration settings are displayed</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Calibration:
    <ul>
      <li>To check: Handles can be moved</li>
      <li>To check: Zoom settings works</li>
      <li>To check: Clicking outside of an handle change the zoom level (ajusted --> 1.0 --> adjusted --> ...)</li>
      <li>To check: When "Ok" is clicked, the configuration is updated with the new settings</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Select another scanner:
    <ul>
      <li>To check: The available resolution list must be reloaded</li>
      <li>To check: The calibration scan must be done using the correct scanner</li>
      <li>To check: When "Apply" is clicked, the configuration is updated with the selected scanner</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Select another resolution:
    <ul>
      <li>To check:<br>
         0.2.x: When "Apply" is clicked, the configuration is updated with the new resolution<br>
         0.3.x: When the dialog, the configuration is updated with the new resolution</li>
    </ul>
   </td>
   <td>OK</td>
   <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Disable OCR:
    <ul>
      <li>To check: When "Apply" is clicked, the configuration is updated with the new OCR setting</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Select OCR + german + 2 angles:
    <ul>
      <li>To check: When "Apply" is clicked, the configuration is updated with the new OCR settings</li>
    </ul>
  </td>
  <td>OK</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Select OCR + french + 2 angles:
    <ul>
      <li>To check: When "Apply" is clicked, the configuration is updated with the new OCR settings</li>
    </ul>
  </td>
  <td>OK</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Select OCR + french + 4 angles:
    <ul>
      <li>To check: When "Apply" is clicked, the configuration is updated with the new OCR settings</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

</table>


### Document viewing

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Zoom level:
    <ul>
      <li>To check: zoom level must be saved when Paperwork stops and restored when Paperwork (re)start</li>
    </ul>
  </td>
  <td>OK</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Sorting:
    <ul>
      <li>To check: sorting must be saved when Paperwork stops and restored when Paperwork (re)start</li>
    </ul>
  </td>
  <td>OK</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Click on a document:
    <ul>
      <li>To check: Document is selected</li>
      <li>To check: Page list is updated</li>
      <li>To check: First page is loaded and then displayed</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Click on a page:
    <ul>
      <li>To check: 0.2.x: The page is selected in the page list</li>
      <li>To check: The page is loaded and then displayed (--> scrolled to the page)</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Scrolling:
    <ul>
      <li>To check: On scrolling, page are loaded as they are displayed</li>
      <li>To check: 0.2.x: Page are correctly selected in the page list</li>
      <li>To check: Page number is updated based on the page on which the user currently is</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Keyword highlighting:
    <ul>
      <li>To check: Words below mouse cursor are highlighted</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Advanced settings --> highlight all keywords:
    <ul>
      <li>To check: All the keywords are highlighted</li>
      <li>To check: When opening another document, keywords are still highlighted</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Windows resizing</td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Predicted labels are displayed in bold</td>
  <td>OK</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Selected labels are checked</td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

</table>


### Search

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Ctrl-F: Jump to to the search text field + select the previous search</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>While typing: Doc list is updated to show only documents containing the keywords (approximate search)</td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>While typing: Page list : Pages of the current document containing the keywords get highlighted</td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>While typing: Keywords are highlighted on the currently displayed page(s)</td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>While typing: Suggestions are provided</td>
  <td></td>
  <td>KO 2015/12/10 <a href="https://github.com/jflesch/paperwork/issues/415">[415]</a>
</tr>

</table>


### Single scan

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Ctrl+N switch to "New document"</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Scan animation: Scan is displayed on-the-fly during scanning</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Scan animation: Red line shows where the scan currently is</td>
  <td>OK</td> 
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>OCR animation: Page is reduced, display 4 times, and rotated 4 times at different angles</td>
  <td>OK</td> 
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>OCR animation: Disabled angles are crossed</td>
  <td>OK</td> 
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>OCR animation: Spinners are displayed on each active page orientation</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>OCR animation: Spinners are removed after each OCR process ends</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>OCR animation: When all the OCR processes are done, zoom on the best one</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>End of scan &amp; OCR: The new page is displayed and selected</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>End of scan &amp; OCR: The document is added in the document list and selected</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Labels are guessed</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

</table>


### Multiple scans

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Multiscan dialog: when the dialog is opened while an editable document is selected, the document list starts with "current document" (+ 0 pages)</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: when the dialog is not opened while an editable document or is opened on a new document, the document list does not start with "current document"</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: Clicking on "add" adds a document to the list with 1 page to scan</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: Clicking on "remove" removes a document from the list</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: Button "Remove" is disable when the selected document is "current document"</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: Clicking on "modify" let changes the number of pages for the selected document</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: Double clicking on the number of pages for a document let change this number</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: When the scan is started, a thumbnails list is displayed (all gray)</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: While scanning, the thumbnails are updated on-the-fly</td>
  <td>OK</td>
</tr>

<tr>
  <td>Multiscan dialog: While running the OCR, a spinner is displayed above the corresponding thumbnail</td>
  <td>OK</td>
</tr>

<tr>
  <td>Main window, for each page: Scan animation: Scan is displayed on-the-fly during scanning</td>
  <td>OK</td> 
</tr>

<tr>
  <td>Main window, for each page: Scan animation: Red line shows where the scan currently is</td>
  <td>OK</td> 
</tr>

<tr>
  <td>Main window, for each page: OCR animation: Page is reduced, display 4 times, and rotated 4 times at different angles</td>
  <td>OK</td> 
</tr>

<tr>
  <td>Main window, for each page: OCR animation: Disabled angles are crossed</td>
  <td>OK</td>
</tr>

<tr>
  <td>Main window, for each page: OCR animation: Spinners are displayed on each page orientation</td>
  <td>OK</td> 
</tr>

<tr>
  <td>Main window, for each page: OCR animation: Spinners are removed after each OCR process ends</td>
  <td>OK</td> 
</tr>

<tr>
  <td>Main window, for each page: OCR animation: When all the OCR processes are done, zoom on the best one</td>
  <td>OK</td> 
</tr>

<tr>
  <td>Main window, for each page: End of scan &amp; OCR: The new page is displayed and selected</td>
  <td>OK</td> 
</tr>

<tr>
  <td>End of scan &amp; OCR: The document is added in the document list and selected</td>
  <td>OK</td> 
</tr>

</table>


### Page editing

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Page cutting:
    <ul>
      <li>The currently displayed page must be updated</li>
      <li>The page thumbnail in the page list must be updated</li>
      <li>The doc thumbnail in the page list must be updated</li>
    </ul>
  </td>
  <td><a href="https://github.com/jflesch/paperwork/issues/326">#326</a></td>
  <td>OK</td>
</tr>

<tr>
  <td>Page rotation:
    <ul>
      <li>The currently displayed page must be updated</li>
      <li>The page thumbnail in the page list must be updated</li>
      <li>The doc thumbnail in the page list must be updated</li>
    </ul>
  </td>
  <td><a href="https://github.com/jflesch/paperwork/issues/326">#326</a></td>
  <td>OK</td>
</tr>

<tr>
  <td>Page cutting + rotation:
    <ul>
      <li>The currently displayed page must be updated</li>
      <li>The page thumbnail in the page list must be updated</li>
      <li>The doc thumbnail in the page list must be updated</li>
    </ul>
  </td>
  <td><a href="https://github.com/jflesch/paperwork/issues/326">#326</a></td>
  <td>KO 2015/12/10 <a href="https://github.com/jflesch/paperwork/issues/418">[418]</a></td>
</tr>

<tr>
  <td>Deleting a page
  </td>
  <td>OK</td>
  <td>OK</td>
</tr>

</table>

### Document editing

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Drag&amp;Drop: Moving pages inside a document
  </td>
  <td>OK</td>
  <td>OK</td>
</tr>

<tr>
  <td>Drag&amp;Drop: Moving pages from a document to another
  </td>
  <td>OK</td>
  <td>OK</td>
</tr>

<tr>
  <td>Drag&amp;Drop: Moving pages from a document to a new one
  </td>
  <td></td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Document edit dialog/panel: changing the date.
    <ul>
      <li>If the order of the document is changed by the date change, the document list must be updated accordingly</li>
      <li>The document must be correctly reselected in the document list</li>
    </ul>
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Document edit dialog: adding keywords + finding them by searching
  </td>
  <td><a href="https://github.com/jflesch/paperwork/issues/327">#327</a></td>
  <td>OK 2015/12/10</td>
</tr>

<tr>
  <td>Ctrl+E opens the document edit dialog
  </td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Deleting a document
  </td>
  <td>OK</td>
  <td>OK 2015/12/10</td>
</tr>

</table>


### Redo OCR

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

  <tr>
    <td>Redo OCR on the current document</td>
    <td>OK</td>
    <td>OK 2015/12/14</td>
  </tr>

  <tr>
    <td>Redo OCR on all the documents</td>
    <td>TODO</td>
  </tr>

</table>


### Printing

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

  <tr>
    <td>Preview of a portrait page(s)</td>
    <td>OK</td>
    <td>OK 2015/12/14</td>
  </tr>

  <tr>
    <td>Printing of a portrait page(s)</td>
    <td>OK</td>
    <td>OK 2015/12/14</td>
  </tr>

  <tr>
    <td>Preview of a landscape page(s)</td>
    <td>OK</td>
    <td>OK 2015/12/14</td>
  </tr>

  <tr>
    <td>Printing of a portrait landscape page(s)</td>
    <td>OK</td>
    <td>OK 2015/12/14</td>
  </tr>

</table>


### Export

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Document export: available formats: PDF</td>
  <td>OK</td>
  <td>OK 2015/12/14</td>
</tr>

<tr>
  <td>Document export: changing the quality update the preview + estimated size</td>
  <td>OK</td>
  <td>OK 2015/12/14</td>
</tr>

<tr>
  <td>Document export: saving</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Page export: available formats: JPG, PNG</td>
  <td>OK</td>
  <td>OK 2015/12/14</td>
</tr>

<tr>
  <td>Page export: changing the quality update the preview + estimated size</td>
  <td>OK</td>
  <td>OK 2015/12/14</td>
</tr>

<tr>
  <td>Page export: changing the format update the preview</td>
  <td>OK</td>
  <td>OK 2015/12/14</td>
</tr>

<tr>
  <td>Page export: saving</td>
  <td>OK</td>
  <td>OK 2015/12/22</td>
</tr>

<tr>
  <td>Document export: multiple PDF exports in a folder</td>
  <td>N/A</td>
  <td>N/A</td>
</tr>



</table>


### Mouse & Keyboard

<table>
  <tr>
    <th></th>
    <th>Version</th>
  </tr>
  <tr>
    <th>Tests</th>
    <th>0.2</th>
    <th>0.3.0</th>
  </tr>

<tr>
  <td>Mouse scrolling with 3rd button</td>
  <td>N/A</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Zoom changed with Ctrl+Mouse wheel</td>
  <td>N/A</td>
  <td>N/A</td>
</tr>

<tr>
  <td>Ctrl+PageUp / Ctrl+PageDown to browse documents</td>
  <td>N/A</td>
  <td>N/A</td>
</tr>

</table>
