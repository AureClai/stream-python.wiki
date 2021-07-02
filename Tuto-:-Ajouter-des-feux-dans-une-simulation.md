```python
import numpy as np

from stream.analysis.analysis import plot_network, plot_travel_times_on_path

Simulation = np.load('fichier_in.npy', allow_pickle=True).item()

"""Ici la partie à modifier
"""

Simulation['Signals'][i] = {
    'nodeID' : num_noeud,
    'cycle' : {
        'green_time' : 20,
        'cycle_time' : 30,

    }
}

np.save('fichier_out.npy', allow_pickle=True)
```

## Lancement

```bash
python -m stream fichier_out.npy
```

