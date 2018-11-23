### Good to know
* Wenn ein Testset Annotationen beinhaltet, und man COCO-Evaluationsergebnisse wie AP, AP50, etc. haben möchte, darf der Name des Sets nicht 'test' beinhalten. Ansonsten wird das einfach ausgeschlossen. Siehe `json_dataset_evaluator.py:55` 
* Wenn man kein coco_* Set testet, muss in der Config folgendes gesetzt werden, damit die Evaluation trotzdem läuft (beim test_net.py-Aufruf):

`TEST:
FORCE_JSON_DATASET_EVAL: True`