### beatBob AI

        //Ansatz1 : Formel für logistisches Wachstum
        // Maximum = 2.5 bobStartSolveTime
        // f(0) = bobStartSolveTime
        // x = status

         /*Ansatz2 : Polynom
          Bekannte Punkte der Funktion:
          f(0) = bobStartSolveTime
          f(-health) = 2.5 * bobStartSolveTime
          f(health) = 0.25 * bobStartSolveTime
          f'(0) = 0
          f'(-health) = 0
          f'(health) = 0

          zusätzlich:

          f''(0) = 0
          f''(-health/2) = 0
          f''(health/2) = 0


          Polynom fünftem Grades
          f(x) = ax^5+bx^4+cx^3+dx^2+ex+f
          f'(x) = 5ax^4+4bx^3+3cx^2+2dx+e
          */

funktion ausgben:

/*
        String funktion = "";
        for(int i = 0; i<x.length;i++){
            funktion  += x[i]+"*x^"+(5-i)+"+";
        }
        System.out.println(funktion);
        */
