****First off, we need an OpenERP page here.  2 Appliances, OpenERP built on Postgres, and Magento (in Library) generally built on MySQL.  The Connector system referenced here has not been released yet for OpenERP 7.  There is a Connector from OpenLabs  (on GitHub, and active as of this writing:  openlabs / magento_integration) that will seemingly do the trick.    (l-arnold)****
****----****
On Bazaar, OpenERP plus the Magento Connector looks very interesting, though somewhat difficult to combine.  If this could be built and packaged together My sense is that it could be a real blockbuster.

I am finding all the Pieces, I just have no Experience Downloading and Installing Packages etc..  so I am putting these for some integration help:  This should Ideally be a "Prebuilt" Appliance.  Magento is fast becoming the 100 lb Gorilla in Ecommerce but it is really isolated from the rest of Business Management.  OpenErp Fills this space, but the two need to work together.  The MagentoERPConnector fills the gap but it is a big chore, it seems, to link them.  If this could be prebuilt and integrated into the Package Management of Bazaar via TurnKey this would be the GoTo method.

(essentially an OPENERP/Magento Connected Build)

Bazaar Branches are here:
* https://launchpad.net/openerp/
* https://launchpad.net/magentoerpconnect

OpenERP is Here:
* http://www.openerp.com/

OpenLabs: One of the Partners in OpenERP/Magento Connector is here:
* http://openlabs.co.in/article/open-erp-magento-integration-new

MagentoConnector Install Directions are somewhat outlined here:
* http://www.openerp.com/forum/topic20961.html
* http://tazjel.blogspot.com/2011/01/openerp-magento-integration.html
* http://www.zbeanztech.com/blog/openerp-magento-integration
 
From the OpenLabs link above the following may also be required:
* Module: [product](https://code.launchpad.net/~openerp/openobject-addons/6.0)
* Module: [base_external_referentials](https://code.launchpad.net/~openerp-commiter/openobject-addons/extra-6.0)
* Module: [base_sale_multichannels](https://code.launchpad.net/~openerp-commiter/openobject-addons/extra-6.0)
* Module: [product_m2mcategories](https://code.launchpad.net/~openerp-commiter/openobject-addons/extra-6.0)

These links seem part of the above, but this is also some of the complication here:
* https://launchpad.net/openobject-addons
* https://code.launchpad.net/~openerp/openobject-addons/6.0
 
I think this is all doable.  For some reason this is all being held behind the veil of Package Managment and to get inside it would be great to have a method that not only got the system started but also let people start to participate in the Branches Forks and Development...
Lots to learn.

I just want a working Ap by Next Week.
