# GuestDomainFactory

Eine Factory um aus der Datenbank geladene _Entities_ in _DomainObjects_ zu übertragen. Dazu wird ein _ModelMapper_ verwendet.

## Methoden

## **getInstanceByID(int id)**
Liefert das gewünschte Domänenobjekte anhand der Datenbank ID zurück. 

### Sample

`   public static GuestDomain getInstanceByID(int id){

        /* Get contact Entity via Data Access Object */
        ContactDao contactDao = ContactDao.getInstance();
        ContactEntity contactEntity = null;
        try {
            contactEntity = contactDao.load(id);
        } catch (PersistLoadException e) {
            logger.info(e.getMessage());
        }

        /* Mapping from Entity to Domain Objects */
        ModelMapper modelMapper = new ModelMapper();
        GuestDomain guestDomain = null;
        if (contactEntity != null) {
           guestDomain = modelMapper.map(contactEntity, GuestDomain.class);
           Collection<ContactNoteDomain> contactNoteDomains = mapCollection(contactEntity.getContactnotesByContactId(), ContactNoteDomain.class);
           guestDomain.setContactNotes(contactNoteDomains);

        } else {
            logger.warn("Null Entity fetched from DAO.");
        }
        return guestDomain;
    }`

### Mapping von Collections

Wenn eine Entity über eine oder mehrere _ManyToOne_ Beziehung verfügt und man die zugehörigen darin vermerkten
Entites auf eine weitere Domain mappen möchte, verwendet man die statische Methode _mapCollection_. 
**Verwendung:**
`Collection<ContactNoteDomain> contactNoteDomains = mapCollection(contactEntity.getContactnotesByContactId(), ContactNoteDomain.class);
`

Ruft man _mapCollection_ auf übergibt man als Source die Collection an Entites und als Destination die gewünschte Klasse, welche man als Collection Typ zurückbekommen möchte (siehe Beispiel). Die erhaltene Collection mit den Domains als Inhalt
muss dann noch auf das entsprechende Ziel gesetzt werden (via Setter beispielsweise).

