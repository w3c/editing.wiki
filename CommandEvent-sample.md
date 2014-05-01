With the following code, a site can handle several different custom commanding scenarios in a consistent way. First, it is able to perform a custom bold command that will work with any method of invoking bold, including different keyboard shortcuts in different localizations, and different input modalities on different devices. Second, if a selection doesn't meet a given custom requirement, they can invoke special handling. Finally, they can perform some new functionalities- "grammarCheck" and "markCode"- using the same code paths as their custom bold and selection. The definition of the custom functions is omitted because the goal here is to show how simple it is to do command routing.

    var editRegion = document.getElementById("editRegion");
    editRegion.addEventListener("keydown", handleKeyDown);
    editRegion.addEventListener("command", handleCommand);
    
    function handleKeyDown(evt){
        switch (evt.key){
        case "g":
            if (evt.ctrlKey){
                document.execCommand('grammarCheck');
                evt.preventDefault();
            }
            break;
        }
        case "c":
            if (evt.ctrlKey && evt.shiftKey){
                document.execCommand('markCode');
                evt.preventDefault();
            }
            break;
        }
    }

    function handleCommand(evt){
        switch (evt.commandType){
        case "bold":
            customBold();
            break;
        case "grammarCheck":
            customGrammerCheck();
            break;
        case "markCode":
            customMarkAsCode();
            break;
        }
        case "selectRight":
            if (!selectionMeetsRequirements()){
                customSelectRight();
            }
            break;
        }
    }