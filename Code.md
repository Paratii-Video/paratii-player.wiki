# Some documentation for developers

## Warnings

@jellegerbrandy @eliawk @geckoslair I pushed, to [frontend branch](https://github.com/paratii-Video/paratii-player/tree/frontend), the alert component that @eliawk, @pedrocasa and I developed.

- To call global alerts use the `import { globalAlert } from '/imports/lib/utils.js'`.
- To call alerts inside the modal use the `import { modalAlert } from '/imports/lib/utils.js'`.

### styles(@pedrocasa feel free to change the colors)
- `globalAlert/modalAlert('<strong>Your message here</strong>. Some text in here')`
![image](https://user-images.githubusercontent.com/320157/32523750-dd64e61c-c403-11e7-8861-359a443acdb4.png)

- `globalAlert/modalAlert('<strong>Your message here</strong>. Some text in here', 'success')`
![image](https://user-images.githubusercontent.com/320157/32523837-3a861e4c-c404-11e7-8fdd-d064b28182a9.png)

- `globalAlert/modalAlert('<strong>Your message here</strong>. Some text in here', 'warning')` 
![image](https://user-images.githubusercontent.com/320157/32523899-805d1786-c404-11e7-9ef3-488d6aa3981c.png)

- `globalAlert/modalAlert('<strong>Your message here</strong>. Some text in here', 'error')`
![image](https://user-images.githubusercontent.com/320157/32523951-b38b0b54-c404-11e7-82ea-12ed64466af0.png)


### options
`globalAlert('<strong>globalAlert</strong> and <strong>modalAlert</strong> You can <a href="/profile">go to a page</a> or <a href="/profile" data-showmodal="confirmLogout">open a modal</a> or <a href="/profile" data-showmodal="confirmLogout" data-closealert>open a modal and close the alert</a>', 'error')`
- `href="/page"` works fine;
- `data-showmodal="modaltemplate"` on a <a> to open a modal;
- `data-closealert` to close the current alert.

![image](https://user-images.githubusercontent.com/320157/32524028-09ad6298-c405-11e7-9c49-9e8f20e3b533.png)




