La Página Raíz (Root) no debe tener botón de regresar ya que es la página desde donde puedes partir y hasta donde puedes llegar.

ionic g page Tercera

app.module.ts
Agregar la página creada (Tercera)

lugar.html
Agregar Botón (click)="navigateToThird()"

lugar.ts
Agregar el método:
navigateToThird() { this.navCtrl.push(TerceraPage) }

Agregar Botón para ir a Home

tercera.html
Agregar Botón (click)="navigateToHome()"

tercera.ts
Agregar el método:
navigateToHome() { this.navCtrl.setRoot(HomePage); }