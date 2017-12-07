### This guide assumes you have the system installed locally. If not, head [here](https://github.com/fsek/web/wiki).


## Complete workflow
These steps describe going from an idea, implementing it and then adding it to the live website.

1. Gör ny branch: git checkout -b ny-branch
2. Skriv din kod
3. Lägg till ändringar i stage: git add -A
4. Klumpa ihop ändringar och beskriv dem: git commit
5. Skriv ett meddelande som beskriver ändringarna
6. Gå till master-branchen för att se om någon annan ändrat något: git checkout master
7. Hämta ner eventuella ändringar: git pull
8. Gå till din egna branch för att sammanfoga ändringarna: git checkout ny-branch
9. Hämta in ändringar från master: git rebase master
10. Lös konflikter genom att gå igenom manuellt eller kör kommandot: git checkout XXX – [filnamn]
XXX = ours för att ta filen från den andra branchen
XXX = theirs för att ha kvar filen
11. Fortsätt med sammanfogningen (om det inte går fortsätt med steg 10): git rebase --continue
12. Skicka filer till branchen på remote: git push (-fu om det inte fungerar)
13. Gå in på github och skapa en pull request där du beskriver vad du gjort och gör eventuella ändringar som bottar och personer föreslår.
