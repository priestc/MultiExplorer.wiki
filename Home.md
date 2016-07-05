Welcome to the MultiExplorer wiki!

## Making the icons

    convert '*.png[100x]' -set filename:f '%t_100x100.%e' +adjoin '%[filename:f]'
    rm *-logo_100x100_100x100.png
    git checkout -- multiexplorer/static/logos/*-logo_100x100.png