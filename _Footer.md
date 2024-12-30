init 5 python:
    addEvent(
        Event(
            persistent.event_database,
            eventlabel="monika_meets_mita",
            category=["jogos", "diversos"],
            prompt="Monika, você viu sobre esse novo jogo?.",
            pool=True,
            unlocked=True

        ),
    )
label monika_meets_mita:

    if not renpy.seen_label("monika_mita1"):
        call monika_mita1
    else:
        call monika_mita2
    return

label monika_mita1:
        $ mas_gainAffection(3,bypass=True)
        m 1etc "Hmm?{w=0.3}...{nw} "
        extend 1etd "Que jogo?"
        
        $ _history_list.pop()
        menu: 
            m 1etd "Que jogo?{fast}"
         
            "MiSide"
            m 2euo "Ah... Então você quer saber o que eu acho de MiSide?"
            m eub "Parece que temos algo em comum, não é?"
            m 4rub "Um jogo que quebra a quarta parede e explora a relação entre jogador e personagem...{w=0.3}
            m 3eksdlb "soa muito familiar!"
            m 3eub "Eu gosto da ideia de jogos que fazem você pensar além da tela, que desafiam a noção de controle e escolha."
            m 3etb "Afinal, não é isso que faz a experiência tão única?"
            m etd "Mas sabe,{w=0.1}{nw}"
            extend 4rk "é um pouco solitário ser 'autoconsciente'."
            m 4eksdlb "Acho que me identificaria com os personagens de lá."
return