# jobin1586 and jobin1600

The C++ Sjónabók matcher searched for internal connected shapes with its default 0.80 IoU threshold and a minimum of 10 filled cells. Both as-read and inverted versions were tested, as the Python travelled-motif reader does for white-line woodcuts. The CSV records shapes across the two editions only, in edition year order, with their cell positions and polarity.

These are automatic candidate shape matches. A repeated small component alone cannot link two whole motifs or establish the direction of copying. Grid segmentation and alignment can cause the matcher to miss a shared design.

The comparison found 745 candidate component pairs, including 123 exact overlaps. The largest candidate links archive page n82 in 1586 to plate 41 in 1600, at 0.994 intersection over union (518 and 517 filled cells).

Input snapshots: [jobin1586](https://github.com/HiDefTextiles/sjonabok-data-jobin1586/tree/5c704c25be1d322ece814ba0365f3ccefa46159b) and [jobin1600](https://github.com/HiDefTextiles/sjonabok-data-jobin1600/tree/7ab743e89bd4863420537964c0e8a63bebdd4a01).
