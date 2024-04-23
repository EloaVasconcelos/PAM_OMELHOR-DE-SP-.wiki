## TELA 1 

![image](https://github.com/EloaVasconcelos/pw---anota-/assets/127448572/74976c9f-aa68-4e5f-a310-723b6349fa71)

## TELA 2 

![image](https://github.com/EloaVasconcelos/O-Melhor-de-SP-/assets/127448572/627e09d2-e5bd-4420-a03c-14e95ce1e1cc)

## TELA 3 

![image](https://github.com/EloaVasconcelos/pw---anota-/assets/127448572/64369570-4b5b-45d1-bcb2-6b46c7ed18cb)

## TELA 4

![image](https://github.com/EloaVasconcelos/O-Melhor-de-SP-/assets/127448572/20d4742b-3ddd-4afd-ad7f-2fa07591a788)

<BR><BR> 

## EXPLICAÇÃO WIDGETS
<br> 

**- Imagem de Fundo: Widget Image.assets**
>
Código: 
>
       Image.asset(
         'assets/background.jpg',
          fit: BoxFit.cover,
          height: double.infinity,
          width: double.infinity,
        ), 

Decorator para background:

      Decorator(
         'assets/background.jpg',
          fit: BoxFit.cover,
          height: double.infinity,
          width: double.infinity,
        ),

> 


**- Textos informativos: Widget Text**
Código:
> Text('O Melhor de SP!'),

**- Ícone para o botão: Widget IconButton**
>
Código: 
>
       IconButton(
         iconSize: 72,
         icon: const Icon(Icons.setinha),
         onPressed: () {
        // ... }, ),

>

**- Ícone: Widget ImageIcon**
Código: 
>
      const ImageIcon(
        this.SetinhaImg, {
        super.key,
        this.size,
        this.color,
        this.semanticLabel,
      });

>


**- Cards: Widget Cards**
Código: 
>       
         Card(
              child: Container(
                padding: EdgeInsets.all(20.0),
                child: Column(
                  children: <Widget>[
                      Text('Macoratti .net'),
                      Text('Quase tudo para .NET')
                  ],
                ),
              ),

>

****- Imagem indicando Pratos e Restaurantes: Widget Image.asset****
Código: 
> Image.asset('images/coxinha.png')


<br><br> 

REFERÊNCIAS 
>
     https://api.flutter.dev/flutter/widgets/ImageIcon/ImageIcon.html
     https://capsistema.com.br/index.php/2023/07/02/como-definir-a-imagem-de-fundo-no-flutter/
     https://www.macoratti.net/19/11/flut_card1.htm
     https://docs.flutter.dev/
>