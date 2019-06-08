Welcome to the M2UF4_RA1_EAF3 wiki!

# **1 Bases de dades d’objectes relacionals**

L’objectiu d’aquesta activitat és conèixer els conceptes i les idees bàsiques de les bases de
Dades d’objectes relacionals.

1. Quins són els conceptes principals de les BDOR?

 - Encapsulació
 - Herència
 - Polimorfisme

2. Quina és la idea bàsica de les BDOR?


El terme base de dades Objecte-relacional s'usa per descriure una base de dades que ha evolucionat des del model relacional
Fins a una base de dades hıbrida, que conté dues tecnologıes: _relacional i d'Objectes._

# **2 Model orientat a objectes**

L’objectiu d’aquesta activitat és conèixer les característiques bàsiques dels models orientats
a objectes.

- Indiqueu quines diferències hi ha entre:
1. Encapsulació i herència
2. Polimorfisme i sobrecàrrega

# **3 Model orientat a objectes II**

Identifiqueu els objectes, els tipus d’objecte, els atributs i els mètodes de la descripció
següent:

L’Arnau es dirigeix al banc per obrir un nou compte corrent. L’encarregat li explica que la
informació que podrà consultar per Internet és el número de compte, el nom del titular, el saldo i
l’interès. També li comenta que podrà gestionar ingressos i fer transferències. Finalment, obre dos comptes, un d’estalvi i un d’habitatge.

_Podeu implementar-lo en llenguatge Java._

**Diagrama de classes**

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/diagrama.png)

**Classes generades**

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/clases.png)


**Habitatge**

```java

public class Habitatge {

	private String NCompte;
	private String nomTitular;
	private float saldo;
	private int interes;

        public Habitatge(String NCompte, String nomTitular, float saldo, int interes) {
		super();
		this.NCompte= NCompte;
		this.nomTitular = nomTitular;
		this.saldo = saldo;
		this.interes = interes;
	}

	public String getNCompte() {
		return this.NCompte;
	}

	public void setNCompte(String NCompte) {
		this.NCompte = NCompte;
	}

	public String getNomTitular() {
		return this.nomTitular;
	}

	public void setNomTitular(String nomTitular) {
		this.nomTitular = nomTitular;
	}

	public float getSaldo() {
		return this.saldo;
	}

	public void setSaldo(float saldo) {
		this.saldo = saldo;
	}

	public int getInteres() {
		return this.interes;
	}

	public void setInteres(int interes) {
		this.interes = interes;
	}

	/**
	 * 
	 * @param quantitatDiners
	 */
	public void ingres(float quantitatDiners) {
		if(quantitatDiners != 0){
                    System.out.println("Diners ingresats correctament.");
                    this.saldo = saldo+quantitatDiners;
                }else{
                    System.out.println("Diners ingresats sense diferència.");
                    this.saldo = saldo;
                }
	}

	/**
	 * 
	 * @param quantiatDiners
	 */
	public void transferencia(float quantiatDiners) {
		if(quantiatDiners != 0){
                    System.out.println("Diners transferits correctament.");
                    this.saldo = saldo-quantiatDiners;
                }else{
                    System.out.println("Diners transferits sense diferència.");
                    this.saldo = saldo;
                }
	}

}

```

**Estalvi**

```java

public class Estalvi{

	private String NCompte;
	private String nomTitular;
	private float saldo;
	private int interes;

        public Estalvi(String NCompte, String nomTitular, float saldo, int interes) {
		super();
		this.NCompte= NCompte;
		this.nomTitular = nomTitular;
		this.saldo = saldo;
		this.interes = interes;
	}

	public String getNCompte() {
		return this.NCompte;
	}

	public void setNCompte(String NCompte) {
		this.NCompte = NCompte;
	}

	public String getNomTitular() {
		return this.nomTitular;
	}

	public void setNomTitular(String nomTitular) {
		this.nomTitular = nomTitular;
	}

	public float getSaldo() {
		return this.saldo;
	}

	public void setSaldo(float saldo) {
		this.saldo = saldo;
	}

	public int getInteres() {
		return this.interes;
	}

	public void setInteres(int interes) {
		this.interes = interes;
	}

	/**
	 * 
	 * @param quantitatDiners
	 */
	public void ingres(float quantitatDiners) {
		if(quantitatDiners != 0){
                    System.out.println("Diners ingresats correctament.");
                    this.saldo = saldo+quantitatDiners;
                }else{
                    System.out.println("Diners ingresats sense diferència.");
                    this.saldo = saldo;
                }
	}

	/**
	 * 
	 * @param quantiatDiners
	 */
	public void transferencia(float quantiatDiners) {
		if(quantiatDiners != 0){
                    System.out.println("Diners transferits correctament.");
                    this.saldo = saldo-quantiatDiners;
                }else{
                    System.out.println("Diners transferits sense diferència.");
                    this.saldo = saldo;
                }
	}

}

```

# **4 Tipus d’objecte**

L’objectiu d’aquesta activitat és conèixer la sintaxi i les clàusules per a la creació de tipus de
dades.

La informació que s’ha d’emmagatzemar és la següent:

BASKET_PLAYER ( nom, alçada, pes, posicio, equip);

**1.** Creeu un tipus de dades compost per emmagatzemar les dades d’un jugador.

```mysql

CREATE OR REPLACE TYPE BASKET_PLAYER AS (

    nom VARCHAR(50),
    alcada INT,
    pes INT,
    posiciÓ INT,
    equip VARCHAR(50)

);

```


**2.** Creeu una taula TEAM que emmagatzemi objectes de tipus jugador.

```mysql

CREATE OR REPLACE TABLE TEAM (

    codi_equip INTEGER PRIMARY KEY,
    entrenador BASKET_TRAINER,
    jugador BASKET_PLAYER

);

```

**3.** Mostreu diferents insercions a la taula i mostrar com utilitzeu el tipus i la taula.

```mysql

INSERT INTO TEAM VALUES('mario',1.71,72.30,2,'Almata Club');
INSERT INTO TEAM VALUES('mariano',1.71,72.30,14,'Almata Club');

```

```mysql

SELECT * FROM TEAM;

```

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/team.png)

```mysql

SELECT * FROM TEAM WHERE jugador.equip LIKE 'Almata Club';

```

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/team2.png)

```mysql

SELECT * FROM TEAM WHERE jugador.nom LIKE 'mario';

```

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/team3.png)

# **5 Taula d’objectes**

L’objectiu d’aquesta activitat és conèixer la sintaxi i les clàusules per crear tipus de dades, i
incorporar aquests tipus a la creació de taules.

La informació que s’ha d’emmagatzemar és la següent:

**CLIENT** (cli_num, cli_nom, carrer, ciutat, cod_pos, tel);

**COMANDA** (ord_num, cli_num, carr_ent, ciu_ent, codp_ent);

Feu les tasques següents:

**1.** Creeu un tipus de dades compost per emmagatzemar les dades de l’adreça d’una comanda.


```mysql

CREATE TYPE COMANDA AS(
	
	ord_num INTEGER ,
	cli_num INTEGER ,
	carr_ent INTEGER ,
	ciu_ent VARCHAR(50),
	codp_ent INTEGER 
	
);

```

**2.** Creeu un tipus de dades compost per emmagatzemar les dades d’un client.

```mysql

CREATE TYPE CLIENT AS(

	cli_num INTEGER ,
	cli_nom VARCHAR(50),
	carrer VARCHAR(50),
	ciutat VARCHAR(50),
	cod_pos INTEGER ,
	tel INTEGER 
	
);

```

**3.** Creeu una taula clients que emmagatzemi objectes de tipus client i indiqueu que el camp
número de client serà l’identificador (clau primària).

```mysql

CREATE TABLE CLIENTREGISTRAT(
	nclient INTEGER PRIMARY KEY,
	client CLIENT
 );

```

**4.** Creeu una taula comandes. Utilitzeu el tipus adreça creat anteriorment i indiqueu que el
camp número d’ordre serà l’identificador. Com es modificarà el codi si utilitzem OID?

```mysql

CREATE TABLE COMANDACLIENT(
	cli_num SERIAL PRIMARY KEY,
	comanda COMANDA
 );

```

**5.** Mostreu diferents insercions a les diferents taules i mostrar com utilitzeu el diferents tipus i
taules.

```mysql

INSERT INTO CLIENT VALUES(1,'mario','santpere','balaguer',25600,666666666);
INSERT INTO CLIENT VALUES(2,'mariano','bellcaire','balaguer',25600,666666666);
INSERT INTO CLIENT VALUES(3,'marianiko','balaguer','balaguer',25600,666666666);

```

```mysql

SELECT * FROM CLIENT;

```

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/client1.png)

```mysql

SELECT * FROM CLIENT WHERE client.cli_num = 1;

```

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/client2.png)

```mysql

SELECT * FROM CLIENT WHERE client.cli_nom LIKE 'marianiko';

```

![](https://github.com/mariocasanova/M2UF4_RA1_EAF3/blob/master/client3.png)