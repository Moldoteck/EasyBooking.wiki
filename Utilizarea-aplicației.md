# Configurarea serverului Apache Tomcat v8.5 din Eclipse
1. Lansați în execuție eclipse.exe din directorul eclipse
2. La workspace treceți: D:\NumeleGrupei\workspace
3. Din meniul aplicației Eclipse selectați Window ➜ Preferences ➜ Server ➜ Runtime Environments ➜ Add… ➜ selectați Apache Tomcat v8.5 ➜ Next > (vezi Fig. 1)
4. La secțiunea Tomcat installation directory: specificați directorul unde este instalat serverul Tomcat (d:\NumeleGrupei\apache-tomcat-8.5.27)
5. Trebuie setat să se folosească un JDK și nu JRE cum este setat implicit, astfel: 
Apăsați butonul Installed JREs... ➜ Add... ➜ Next > ➜ Directory ➜ selectați calea spre JDK-ul instalat (e.g., c:\Program Files\Java\jdk1.8.0_161\) ➜ Finish ➜ bifați jdk1.8.0_161 ➜ Ok ➜ selectați din dropdown-ul JRE: opțiunea jdk1.8.0_161
6. Finish ➜ Ok
## Crearea aplicației server
### Crearea aplicației server
1. Din meniul aplicației Eclipse selectați File ➜ New ➜ Other… ➜ Web ➜ Dynamic Web Project ➜ Next >
2. Introduceți numele proiectului (e.g., ProiectServiciiWeb) (vezi Fig. 2) ➜ Next > ➜ Next > ➜ bifați opțiunea Generate web.xml deployment descriptor ➜ Finish
### Adăugarea Jersey pentru Java API for RESTful Services (JAX - RS)
1. Descărcați framework-ul Jersey sau direct arhiva jaxrs-ri-2.26.zip.
2. Copiați toate fișierele .jar din arhiva descărcată în directorul WebContent/WEB-INF/lib al proiectului (e.g., D:\NumeleGrupei\workspace\ProiectServiciiWeb\WebContent\WEB-INF\lib\). 
**Atenție! Trebuie copiate toate fișierele din arhiva respectivă fără structura de directoare.**
3. Din Eclipse, dați click pe numele proiectului din Project Explorer și apăsați tasta F5 (Refresh) pentru a apărea fișierele copiate și în Eclipse.
 

