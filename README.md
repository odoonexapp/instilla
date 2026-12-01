# test20autoinstallante

Repo di **test odoo.sh** per Odoo 20 Enterprise: replica la struttura addon del
Master (`odoonexapp/master_20_ee`) per provare il **ripristino** di un backup.

## Struttura

- `modules/` — 38 submodule (10 privati Nexapp + 28 OCA pubblici), pinnati agli
  stessi commit del Master.
- `requirements.txt` — dipendenze pip non presenti nell'immagine base, richieste
  dagli `external_dependencies` dei moduli.

odoo.sh scansiona automaticamente le sottocartelle di `modules/` per l'addons path.

## Submodule privati (deploy key richieste)

La public key del progetto odoo.sh va aggiunta in **sola lettura** su:

- `odoonexapp/nexapp_trial_reset`
- `odoonexapp/nexapp-collection-ob-clienti`
- `odoonexapp/nexapp-collection-sh`
- `odoonexapp/nexapp-collection`
- `odoonexapp/na_wip_module`
- `odoonexapp/nexapp-account`
- `odoonexapp/nexapp-base`
- `odoonexapp/nexapp-stock`
- `odoonexapp/nexapp-purchase`
- `odoonexapp/nexapp-sale`

I 28 submodule OCA sono pubblici (HTTPS) → nessuna key.

## Note

- Il submodule `modules/enterprise` **non** è incluso: su odoo.sh il codice
  Enterprise è fornito dalla piattaforma.
