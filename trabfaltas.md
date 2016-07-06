BoletoBuilder.java
```java
import java.util.Calendar;

public abstract class BoletoBuilder {
    public abstract void buildSacado(String sacado);
    public abstract void buildCedente(String cedente);
    public abstract void buildValor(double valor);
    public abstract void buildVencimento(Calendar vencimento);
    public abstract void buildNossoNr(int nossoNr);
    public abstract void buildLogo(int logo);
    public abstract void buildBarCodeByStandard();// soh codigo 
    public abstract void buildLinhaDigitavelByStandard();
    public void buildLinhaDigitavel(){ //linha final
        //linha digitavel a partir de algum padrao  
    }
    public void buildBarCode(){ // img final
        //bar code a partir de algum padrao
    }
}
```
BBBoletoBuilder.java
```java
import java.util.Calendar;

public class BBBoletoBuilder extends BoletoBuilder {
    private String sacado;
    private String cedente;
    private double valor;
    private Calendar vencimento;
    private int nossoNr;
    private String barCode;
    private String linhaDigitavel;
    private int logo;

    public void buildSacado(String sacado){
        this.sacado = sacado;
    }
    public void buildCedente (String cedente){
        this.cedente = cedente;
    }
    public void buildValor (double valor){
        this.valor = valor;
    }
    public void buildVencimento(Calendar vencimento) {
        this.vencimento = vencimento;
    }
    public void buildNossoNumero(int nossoNr){
        this.nossoNr = nossoNr;
    }
    public void buildBarcode(String barCode){
        this.barCode = barCode;
    }
    public void buildLinhaDigitavel(String linhaDigitavel){
        this.linhaDigitavel = linhaDigitavel;
    }
    public void buildLogo(int logo){
        this.logo = logo;
    }
    public void buildBarCodeByStandard(){
        // constroi codigo para ser processsado em buildBarCode
    }
    public void buildLinhaDigitavelByStandard(){
        // constroi linha digitavel pra ser processado em buildLinhaDigitavel
    }
    public Boleto getBoleto(){
        return new BBBoleto(sacado, cedente, valor, vencimento, nossoNr, 
        	barCode, linhaDigitavel, logo);
    }
}
```
Boleto.java
```java
import java.util.Calendar;

public interface Boleto<T> {
    String getSacado();
    String getCedente();
    double getValor();
    Calendar getVencimento();
    int getNossoNr();
    String getBarcode();
    String getLinhaDigitavel();
    int getLogo();
    T clone();
   // String toString();
}
```
BBBoleto.java
```java
import java.util.Calendar;

public class BBBoleto implements Boleto {
    private String sacado;
    private String cedente;
    private double valor;
    private Calendar vencimento;
    private int nossoNr;
    private String barCode;
    private String linhaDigitavel;
    private int logo;

    public BBBoleto ( String sacado, String cedente, double valor, 
    	Calendar vencimento, int nossoNr, String barCode, String linhaDigitavel, int logo) {
        this.sacado = sacado;
        this.cedente = cedente;
        this.valor = valor;
        this.vencimento = vencimento;
        this.nossoNr = nossoNr;
        this.barCode = barCode;
        this.linhaDigitavel = linhaDigitavel;
        this.logo = logo;
    }
    public String getSacado(){
        return this.sacado;
    }
    public String getCedente () {
        return this.cedente;
    }
    public double getValor (){
        return this.valor;
    }
    
    public Calendar getVencimento() {
        return this.vencimento;
    }
    public int getNossoNumero(){
        return this.nossoNr;
    }
    public String getBarcode(){
        return this.barCode;
    }
    public String getLinhaDigitavel(){
        return this.linhaDigitavel;
    }
    public int getLogo(){
        return this.logo;
    }
    public Boleto clone(){
        String sacado = this.sacado;
        String cedente = this.cedente;
        double valor = this.valor;
        Calendar vencimento = (Calendar) this.vencimento.clone();
        int nossoNr = this.nossoNr;
        String barCode = this.barCode;
        String linhaDigitavel = this.linhaDigitavel;
        int logo = this.logo;
        Boleto boleto = new Boleto(sacado, cedente, valor, vencimento, nossoNr, 
        	barCode, linhaDigitavel, logo);
        return boleto;
    }

}
```
