# Some documentation for developers

**The idea is that these pages will contain useful information for developers on the Paratii player. At the moment, it is  just a start.**

The place to start out in any case is the [README file](https://github.com/Paratii-Video/paratii-player/blob/master/README.md)


## Modals

Usage:

    import { showModal, hideModal } from '/imports/lib/utils.js'
    showModal('showSeed') // will open the 'showSeed' modal 
    showModal('createNewWallet', {backdrop: 'static'}) // will open createNewWallet with the given options
    hideModal() // will hide any open modal



## Warnings and alerts

- To **open** global alerts use the `import { showGlobalAlert } from '/imports/lib/utils.js'`.
- To **hide** global alerts use the `import { hideGlobalAlert } from '/imports/lib/utils.js'`.
- To **open** alerts inside the modal use the `import { showModalAlert } from '/imports/lib/utils.js'`.
- To **hide** alerts inside the modal use the `import { hideModalAlert } from '/imports/lib/utils.js'`.


### styles

- `showGlobalAlert/showModalAlert('<strong>Your message here</strong>. Some text in here')`
![image](https://user-images.githubusercontent.com/320157/32523750-dd64e61c-c403-11e7-8861-359a443acdb4.png)

- `showGlobalAlert/showModalAlert('<strong>Your message here</strong>. Some text in here', 'success')`
![image](https://user-images.githubusercontent.com/320157/32523837-3a861e4c-c404-11e7-8fdd-d064b28182a9.png)

- `showGlobalAlert/showModalAlert('<strong>Your message here</strong>. Some text in here', 'warning')` 
![image](https://user-images.githubusercontent.com/320157/32523899-805d1786-c404-11e7-9ef3-488d6aa3981c.png)

- `showGlobalAlert/showModalAlert('<strong>Your message here</strong>. Some text in here', 'error')`
![image](https://user-images.githubusercontent.com/320157/32523951-b38b0b54-c404-11e7-82ea-12ed64466af0.png)


### options
`showGlobalAlert('<strong>globalAlert</strong> and <strong>modalAlert</strong> You can <a href="/profile">go to a page</a> or <a href="/profile" data-showmodal="confirmLogout">open a modal</a> or <a href="/profile" data-showmodal="confirmLogout" data-closealert>open a modal and close the alert</a>', 'error')`
- `href="/page"` works fine;
- `data-showmodal="modaltemplate"` on a <a> to open a modal;
- `data-closealert` to close the current alert.

![image](https://user-images.githubusercontent.com/320157/32524028-09ad6298-c405-11e7-9c49-9e8f20e3b533.png)




