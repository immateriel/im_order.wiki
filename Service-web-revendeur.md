# Service Web revendeur

####  Dernière modification de cette page le 3 décembre 2012 à 11:10.

## Sommaire

  * 1 Introduction
    * 1.1 Requête et réponse
    * 1.2 Différence entre ID immatériel et ID revendeur
    * 1.3 Processus
    * 1.4 Codes d'erreur communs
  * 2 Récupération des métadonnées
    * 2.1 Trouver un ou plusieurs titres (Vocabulaire XML&nbsp_place_holder;: immatériel.fr)
      * 2.1.1 Arguments
        * 2.1.1.1 Commun
        * 2.1.1.2 Argument de recherche
      * 2.1.2 Réponse
        * 2.1.2.1 A propos de la réponse
      * 2.1.3 Codes d'erreur
    * 2.2 (OBSOLÈTE) Trouver un ou plusieurs titres (vocabulaire ONIX)
    * 2.3 Trouver un ou plusieurs titres (vocabulaire ONIX 3.0)
    * 2.4 Trouver un ou plusieurs titres (format Unimarc)
  * 3 Processus de commande
    * 3.1 Créer un ID pour un client
      * 3.1.1 Arguments
        * 3.1.1.1 Obligatoire
        * 3.1.1.2 Facultatif
      * 3.1.2 Réponse
      * 3.1.3 Codes d'erreur
    * 3.2 Créer une nouvelle commande
      * 3.2.1 Arguments
        * 3.2.1.1 Obligatoire
      * 3.2.2 Réponse
      * 3.2.3 Codes d'erreur
    * 3.3 Vérifier la capacité de retour
      * 3.3.1 Arguments
        * 3.3.1.1 Obligatoire
        * 3.3.1.2 Facultatif
      * 3.3.2 Réponse
    * 3.4 Effectuer un retour
      * 3.4.1 Arguments
        * 3.4.1.1 Obligatoire
        * 3.4.1.2 Facultatif
      * 3.4.2 Réponse
    * 3.5 Liste des téléchargements disponible pour une commande
      * 3.5.1 Arguments
        * 3.5.1.1 Obligatoire
      * 3.5.2 Réponse
      * 3.5.3 Codes d'erreur
    * 3.6 Liste des téléchargements disponibles pour un client donné
      * 3.6.1 Arguments
        * 3.6.1.1 Obligatoire
      * 3.6.2 Réponse
      * 3.6.3 Codes d'erreur
    * 3.7 Ajouter un revendeur (accès limité distributeurs)
      * 3.7.1 Arguments
        * 3.7.1.1 Obligatoire
        * 3.7.1.2 Facultatif
      * 3.7.2 Réponse

##  Introduction

####  Requête et réponse

Les requêtes se font via une commande HTTP GET ou POST. La réponse est
retournée via un flux XML.

####  Différence entre ID immatériel et ID revendeur

L'ID immatériel est l'ID fournit par immatériel.fr pour une entité donnée.
L'ID revendeur quant à elle est l'ID définie par le revendeur dans sa propre
base.

####  Processus

Le processus de commande se compose en trois étapes&nbsp_place_holder;:

  * création de l'ID client 
  * création de la commande 
  * récupération des URL d'accès 

####  Codes d'erreur communs

  * InvalidKey&nbsp_place_holder;: la clé d'API est invalide 
  * UnknownReseller&nbsp_place_holder;: le revendeur spécifié est inconnu 
  * Forbidden&nbsp_place_holder;: l'accès à cette requête est interdite 
  * InternalError&nbsp_place_holder;: une erreur indéterminée est survenue 
  * DataMissing&nbsp_place_holder;: des arguments obligatoires n'ont pas été renseignés 

##  Récupération des métadonnées

###  Trouver un ou plusieurs titres (Vocabulaire XML&nbsp_place_holder;:
immatériel.fr)

[https://ws.immateriel.fr/fr/web_service/book_query](https://ws.immateriel.fr/
fr/web_service/book_query)

####  Arguments

#####  Commun

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 

#####  Argument de recherche

  * **isbn**&nbsp_place_holder;: ISBN de l'ouvrage 
  * **publisher_id**&nbsp_place_holder;: ID immatériel.fr de l'éditeur ou **publisher_dilicom_gencod**&nbsp_place_holder;: ID dilicom de l'éditeur 
  * **since**&nbsp_place_holder;: titres ajoutés/modifiés depuis cette date format AAAA-MM-JJ 
  * **q**&nbsp_place_holder;: champ de recherche libre "Indisponible" 

_Si aucun argument de recherche n'est spécifié, tous les titres disponibles à
la vente pour le revendeur sont retournés_

####  Réponse

La réponse renvoyée est un flux xml validable à l'aide d'un [schéma Relax NG](
http://nu.immateriel.fr/documentation/index.php/Service_Web_revendeur/Sch%C3%A
9ma_pour_les_m%C3%A9tadonn%C3%A9es_%C3%A0_destination_des_revendeurs_%28format
_Relax_NG%29) (voir aussi la version _human-friendly_ [en syntaxe compacte](ht
tp://nu.immateriel.fr/documentation/index.php/Service_Web_revendeur/Sch%C3%A9m
a_pour_les_m%C3%A9tadonn%C3%A9es_%C3%A0_destination_des_revendeurs_%28format_R
elax_NG%2C_version_compacte%29) et [la version du W3C](http://nu.immateriel.fr
/documentation/index.php/Service_Web_revendeur/Sch%C3%A9ma_pour_les_m%C3%A9tad
onn%C3%A9es_%C3%A0_destination_des_revendeurs_%28format_W3C%29)).

    
    <response>
     <result type="Books">
      <book isbn="ISBN">
       <title>TITRE</title>
       <edition>EDITION</edition>
       <publisher>EDITEUR</publisher>
       <published_at>DATE_PUBLICATION</published_at>
       <author>AUTEUR</author>
       <summary>
        RESUME COURT
       </summary>
       <label>LIBELE</label>
       <price>PRIX</price>
       <products>
        <product label="Numérique" isbn="ISBN" price="PRIX" available="true">
         <resources>
          <resource support="immateriel" name="PDF" mimetype="application/pdf" protection="watermark"/>
         </resources>
        </product>
         ...
       </products>
      </book>
      <subscription isbn="ISBN">
        <title>TITRE</title>
        <publisher>EDITEUR</publisher>
        <summary>
         RESUME COURT
        </summary>
        <price>PRIX</price>
        <includes>
          <book isbn="ISBN">
            <resources>
              ...
            </resources>
          </book>
        </includes>
      </subscription>
     </result>
    </response>
    

#####  A propos de la réponse

Une œuvre (_book_) est associée à 1 ou plusieurs offres (_product_), une offre
est composée de 1 ou plusieurs ressources (_resource_). Toutes les offres
associées à une œuvre partagent les mêmes métadonnées&nbsp_place_holder;; les
seules différences sont le prix, les ressources et l'isbn.

**Notez que c'est l'ISBN de l'offre (_product_) qu'il faut utiliser pour passer commande.**

####  Codes d'erreur

_Codes communs uniquement_

###  (OBSOLÈTE) Trouver un ou plusieurs titres (vocabulaire ONIX)

[https://ws.immateriel.fr/fr/web_service/book_query_onix](https://ws.immaterie
l.fr/fr/web_service/book_query_onix)

_Mêmes arguments que pour le XML immatériel.fr, mais résultats sous la forme
ONIX 2.1_

###  Trouver un ou plusieurs titres (vocabulaire ONIX 3.0)

[https://ws.immateriel.fr/fr/web_service/book_query_onix_3_dilicom](https://ws
.immateriel.fr/fr/web_service/book_query_onix_3_dilicom)

_Mêmes arguments que pour le XML immatériel.fr, mais résultats sous la forme
ONIX 3.0_

###  Trouver un ou plusieurs titres (format Unimarc)

[https://ws.immateriel.fr/fr/web_service/book_query_unimarc](https://ws.immate
riel.fr/fr/web_service/book_query_unimarc)

(Incomplet) _Mêmes arguments que pour le XML immatériel.fr, mais résultats
sous la forme Unimarc_

##  Processus de commande

###  Créer un ID pour un client

[https://ws.immateriel.fr/fr/web_service/push_customer](https://ws.immateriel.
fr/fr/web_service/push_customer)

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **customer_uid**&nbsp_place_holder;: ID client revendeur 
  * **email**&nbsp_place_holder;: email client 
  * **firstname**&nbsp_place_holder;: prénom client 
  * **lastname**&nbsp_place_holder;: nom client 
  * **country**&nbsp_place_holder;: pays adresse client (ISO-3166) 

#####  Facultatif

  * **company**&nbsp_place_holder;: nom société 
  * **street**&nbsp_place_holder;: rue adresse client 
  * **complement**&nbsp_place_holder;: complement adresse client 
  * **zipcode**&nbsp_place_holder;: code postal adresse client 
  * **city**&nbsp_place_holder;: ville adresse client 

####  Réponse

    
    <response>
      <result id="ID_immateriel" customer_uid="UID_revendeur" type="CustomerCreated" login="email@client.fr" password="MDP">OK</result>
    </response>
    

  * **id**&nbsp_place_holder;: ID du client dans la base immatériel.fr 
  * **customer_uid**&nbsp_place_holder;: ID du client dans la base du revendeur 
  * **login**&nbsp_place_holder;: identifiant du client 
  * **password**&nbsp_place_holder;: mot de passe du client 

####  Codes d'erreur

  * ExistingCustomer&nbsp_place_holder;: le client a déjà été ajouté dans la base 

###  Créer une nouvelle commande

[https://ws.immateriel.fr/fr/web_service/push_order](https://ws.immateriel.fr/
fr/web_service/push_order)

Si vous agissez au nom de plusieurs libraires, il est nécessaire de commencer
par s'assurer que le libraire responsable de la commande existe dans notre
base. Pour cela, rendez-vous à la section [concernant les agrégateurs de libra
iries](http://nu.immateriel.fr/documentation/index.php/Service_Web_revendeur#A
jouter_un_revendeur_.28acc.C3.A8s_limit.C3.A9_distributeurs.29).

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **order_uid**&nbsp_place_holder;: ID commande revendeur 
  * **customer_uid**&nbsp_place_holder;: ID client revendeur 
  * **(OBSOLÈTE, ne plus utiliser) books**&nbsp_place_holder;: liste ISBN des produits sous la forme &books[]=ISBN1&books[]=ISBN2&books[]=ISBN3 
  * **order_lines**&nbsp_place_holder;: table de hachage des lignes de commandes ayant pour chaque produit&nbsp_place_holder;: 
    * **price**&nbsp_place_holder;: prix en centimes 
    * **currency** (facultatif, EUR par défaut)&nbsp_place_holder;: devise 
    * **qty**&nbsp_place_holder;: quantité commandée 

**order_lines** doit être sous la forme &order_lines[ISBN1][price]=PRIX1&order_lines[ISBN1][qty]=QUANTITE1&order_lines[ISBN2][price]=PRIX2&order_lines[ISBN2][qty]=QUANTITE2 Le prix doit être renseigné en centimes (4,99 euros doit être indiqué 499). Pour nos partenaires hors UE, il est également possible d'indiquer la devise via order_lines[ISBN1][currency]=CAD 

Renseigner une liste de titres pour une même commande permet d'économiser sur
les E/S réseaux et ainsi d'accélérer le passage de commande lorsque plusieurs
titres sont commandés.

####  Réponse

    
    <response>
      <result type="OrderCreated" download_key="CLETELECHARGEMENT" tax="xxx" amount="yyy" id="ID_immateriel" order_uid="UID_revendeur">OK</result>
    </response>
    

  * **id**&nbsp_place_holder;: ID de la commande dans la base immatériel.fr 
  * **order_uid**&nbsp_place_holder;: ID de la commande dans la base du revendeur 
  * **download_key**&nbsp_place_holder;: clé de téléchargement pour la commande 
  * **amount**&nbsp_place_holder;: montant total de la commande 
  * **tax**&nbsp_place_holder;: montant total des taxes 

####  Codes d'erreur

  * ExistingOrder&nbsp_place_holder;: la commande existe déjà dans la base 
  * SellForbidden&nbsp_place_holder;: vous n'êtes pas autorisé à commander un ou plusieurs des titres demandés 
  * UnknownCustomer&nbsp_place_holder;: le client n'existe pas dans la base&nbsp_place_holder;: commencez par le créer via la commande push_customer 

###  Vérifier la capacité de retour

[https://ws.immateriel.fr/fr/web_service/voidable_order](https://ws.immateriel
.fr/fr/web_service/voidable_order)

Il est possible pour le revendeur d'effectuer des retours dans certaines
conditions, par défaut un titre qui n'a pas été téléchargé, ou dont le DRM n'a
pas été activé, peut être retourner. Afin d'effectuer un retour, il faut
d'abord vérifier si le retour est possible.

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **order_uid**&nbsp_place_holder;: ID commande revendeur 
  * **customer_uid**&nbsp_place_holder;: ID client revendeur 

#####  Facultatif

  * **books**&nbsp_place_holder;: liste ISBN des produits à tester sous la forme &books[]=ISBN1&books[]=ISBN2&books[]=ISBN3. Par défaut toute la commande sera testée 

####  Réponse

Si un des produits ne peut pas être annulés, une liste des
téléchargements/activations DRM est renvoyé

    
    <response>
     <result type="OrderNotVoidable" order_uid="UID">
      <product isbn="ISBN">
         <downloaded name="PDF" mimetype="application/pdf" last_download=""/>
      </product>
     </result>
    </response>
    

Sinon

    
    <response>
     <result type="OrderVoidable" id="ID" order_uid="UID">OK</result>
    </response>
    

###  Effectuer un retour

[https://ws.immateriel.fr/fr/web_service/cancel_order](https://ws.immateriel.f
r/fr/web_service/cancel_order) Attention, un seul retour est possible par
commande.

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **order_uid**&nbsp_place_holder;: ID commande revendeur 
  * **customer_uid**&nbsp_place_holder;: ID client revendeur 

#####  Facultatif

  * **books**&nbsp_place_holder;: liste ISBN des produits à annuler sous la forme &books[]=ISBN1&books[]=ISBN2&books[]=ISBN3. Par défaut toute la commande sera annulée 

####  Réponse

    
    <response>
     <result type="OrderCanceled" id="ID" return_id="IDRETOUR" order_uid="UID">OK</result>
    </response>
    

###  Liste des téléchargements disponible pour une commande

[https://ws.immateriel.fr/fr/web_service/order_download_list](https://ws.immat
eriel.fr/fr/web_service/order_download_list)

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **order_uid**&nbsp_place_holder;: ID commande revendeur 

####  Réponse

    
    <response>
     <result type="DownloadList" order_uid="UID">
      <product isbn="ISBN">
       <link url="[http://ws.immateriel.fr/fr/web_service/download?resource_id=ID&download_key=DLKEY](http://ws.immateriel.fr/fr/web_service/download?resource_id=ID&download_key=DLKEY)" 
            name="PDF" format_key="pdf" mimetype="application/pdf"/>
      </product>
     </result>
    </response>
    

  * **url**&nbsp_place_holder;: lien vers la ressource 
  * **name**&nbsp_place_holder;: nom de la ressource 
  * **mimetype**&nbsp_place_holder;: type MIME de la ressource 
  * **format_key**&nbsp_place_holder;: clé du format de la ressource 

####  Codes d'erreur

  * UnknownOrder&nbsp_place_holder;: la commande n'existe pas dans la base 

###  Liste des téléchargements disponibles pour un client donné

[https://ws.immateriel.fr/fr/web_service/customer_download_list](https://ws.im
materiel.fr/fr/web_service/customer_download_list)

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **reseller_id**&nbsp_place_holder;: ID revendeur immatériel.fr ou **reseller_dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **customer_uid**&nbsp_place_holder;: ID client revendeur 

####  Réponse

voir liste pour une commande

####  Codes d'erreur

  * UnknownCustomer&nbsp_place_holder;: le client n'existe pas dans la base 

###  Ajouter un revendeur (accès limité distributeurs)

[https://ws.immateriel.fr/fr/web_service/push_reseller](https://ws.immateriel.
fr/fr/web_service/push_reseller)

####  Arguments

#####  Obligatoire

  * **api_key**&nbsp_place_holder;: Clé d'identification 
  * **dilicom_gencod**&nbsp_place_holder;: ID revendeur dilicom 
  * **company_name**&nbsp_place_holder;: nom revendeur 
  * **country**&nbsp_place_holder;: pays adresse revendeur (ISO-3166) 

#####  Facultatif

  * **street**&nbsp_place_holder;: rue adresse revendeur 
  * **complement**&nbsp_place_holder;: complement adresse revendeur 
  * **zipcode**&nbsp_place_holder;: code postal adresse revendeur 
  * **city**&nbsp_place_holder;: ville adresse revendeur 

####  Réponse

    
    <response>
      <result id='ID_immateriel' reseller_dilicom_gencod="UID" type="ResellerCreated">OK</result>
    </response>
    

  * **id**&nbsp_place_holder;: ID du revendeur dans la base immatériel.fr 
  * **reseller_dilicom_gencod**&nbsp_place_holder;: gencod dilicom du revendeur 

  

