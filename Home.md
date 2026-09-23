package com.moon.thread2;

public class Main {

    Contatore contatore = new Contatore(0, 10);
    Lavoratore lavoratore1 = new Lavoratore("gianni", contatore);
    Lavoratore lavoratore2 = new Lavoratore("rocco", contatore);
    Thread thread1 = new Thread(lavoratore1);
    Thread thread2 = new Thread(lavoratore2);

  
    

}

-------------
package com.moon.thread2;

public class Contatore {

    private int contatore = 0;
    private int valoreMassimo = 10;



    public Contatore(int contatore, int valoreMassimo) {
        this.contatore = contatore;
        this.valoreMassimo = valoreMassimo;
    }

    

    public int getContatore() {
        return contatore;
    }



    public void setContatore(int contatore) {
        this.contatore = contatore;
    }



    public int getValoreMassimo() {
        return valoreMassimo;
    }



    public void setValoreMassimo(int valoreMassimo) {
        this.valoreMassimo = valoreMassimo;
    }



    public synchronized boolean incrementa(String nomeThread){
        if (contatore<valoreMassimo) {
            contatore++;
            System.out.println(nomeThread + " ha incrementato a " + contatore);
            return true;
        }
        return false;
    }



    @Override
    public String toString() {
        return "Contatore [contatore=" + contatore + ", valoreMassimo=" + valoreMassimo + "]";
    }

    
}


-------
package com.moon.thread2;

public class Lavoratore implements Runnable{

    Contatore contatoreMain = new Contatore(0, 10);
    String nome;
    public Lavoratore(String nome, Contatore contatore){

        this.nome = nome;
        this.contatoreMain = contatore;
    }


    @Override
    public void run() {
        boolean status = true;
        while (status) {
            contatoreMain.incrementa(nome);
            try {
                Thread.sleep(250);
            } catch (InterruptedException e) {
                // TODO Auto-generated catch block
                e.printStackTrace();
            }
        }
    }

}

