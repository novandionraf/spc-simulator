# SPC Simulator

**Version 1.1.0**

Explore statistical process control (SPC) and process capability with simulated measurements. Open [index.html](index.html) in a browser to run it locally. The simulator works offline and needs no installation or build step.

## Try a one-minute experiment

1. Keep the defaults and pause the **Shewhart** chart. The process mean is 50 and the standard deviation is 1. Control limits are 47 and 53. Product specifications are 45 and 55.
2. Choose **R1 · Extreme point** and select **Inject now**. The new value is either 46.2 or 53.8. It crosses a control limit and still meets the specifications.
3. Select **CSV all** and inspect the last row. The specification result is `PASS` and the Shewhart result is `FAIL`. The signal calls for investigating a process change.
4. Set the specifications to 48 and 52, then choose **Apply & restart**. The process still has the same baseline mean and variation. Its theoretical Cp falls from 1.67 to 0.67. The displayed estimate varies with the sample.

## Read the charts

| Chart | What to watch for |
| --- | --- |
| Shewhart Individual Chart | Each point is one reading. The eight Nelson rules flag unusual points and patterns. Open **Guide** for all eight definitions. |
| CUSUM | The two lines accumulate evidence of upward and downward shifts. The side that crosses its threshold resets on the next reading. |
| EWMA | Each reading contributes 20% of the new weighted average. Persistent changes move the line toward a control limit. |

All three charts use the same readings. Pause after injecting a pattern and switch charts to compare responses. Amber bands identify injected readings. Red points mark signals. On the Shewhart chart, small red labels identify each matching Nelson rule. For example, `R1, R2` means the same reading triggered both rules. When labels would overlap, hover over the point to see all matches. A baseline sequence can trigger a Nelson rule by chance, even when the simulation settings stay fixed.

## Interpret capability

**Cp** compares the specification width with six estimated within-process standard deviations. **Cpk** also accounts for how close the sample mean is to the nearer specification limit. Moving the mean away from the specification midpoint can reduce Cpk while Cp stays similar.

The simulator estimates within-process sigma from the average moving range of consecutive readings divided by 1.128. The dashboard uses the selected rolling window. The CSV includes every reading in the current run, including the initial 60. Export before resetting, applying settings or reloading.

This is a teaching simulation. Investigate signals and check stability, sample size and distribution assumptions before interpreting capability. A short window without signals cannot establish stability.

## Share on GitHub Pages

Upload `index.html`, `README.md` and `LICENSE` to the repository root. In **Settings → Pages**, choose **Deploy from a branch**, select the branch containing these files and **/ (root)**, then save. Share the site URL shown in Pages after deployment.

## License

SPC Simulator is available under the [MIT License](LICENSE). The standalone HTML file includes the same notice so it stays with the simulator when shared separately.
