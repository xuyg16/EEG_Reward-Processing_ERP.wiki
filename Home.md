Welcome to the EEG_Reward-Processing_ERP wiki!
Zapline?
re-reference? 
icaEEG?

statistics: one-way repeated-measures ANOVA + repeated-measures / paired t-test + Cohen’s d / η²


For the main ERP analysis, we quantified the FRN/RewP as a peak-to-peak amplitude measure (negative-to-positive deflection within 200–350 ms at FCz), which better captures the biphasic nature of the feedback-related complex and has been widely used in the FRN/RewP literature. We note that mean-amplitude measures are generally more robust to noise, and therefore report supplementary analyses using mean amplitude to confirm the robustness of the effects. 



import numpy as np
import matplotlib.pyplot as plt

def plot_eeg_compare(times, unproc, proc, ch_names,
                     offset_step=50.0,  # 每个通道向上偏移多少(同你的数据单位，比如 µV)
                     lw=0.7):
    """
    times: (n_times,)
    unproc/proc: (n_channels, n_times)
    ch_names: list[str] length n_channels
    offset_step: 通道间垂直间距（单位同数据）
    """
    assert unproc.shape == proc.shape
    n_ch, n_t = unproc.shape

    # 上面通道在上：反过来排
    offsets = np.arange(n_ch)[::-1] * offset_step

    fig, axes = plt.subplots(
        2, 1, sharex=True, figsize=(16, 9), constrained_layout=True
    )

    for ax, data, title in [
        (axes[0], unproc, "Unprocessed"),
        (axes[1], proc,   "Processed"),
    ]:
        for i in range(n_ch):
            ax.plot(times, data[i] + offsets[i], lw=lw)
        ax.set_yticks(offsets)
        ax.set_yticklabels(ch_names)
        ax.set_title(title)
        ax.set_ylabel("Channels (offset)")

    axes[-1].set_xlabel("Time (s)")
    return fig, axes

用法示例：
- times = ...
- unproc = ...  # shape (n_channels, n_times)
- proc = ...
- ch_names = ["Fp1","F3",...]
- fig, axes = plot_eeg_compare(times, unproc, proc, ch_names, offset_step=40.0)
- plt.show()






import numpy as np
import matplotlib.pyplot as plt

def plot_processed_vs_unprocessed(times, unproc, proc, ch_names=None,
                                  offset_step=None, lw=0.8,
                                  alpha_unproc=0.9, alpha_proc=0.9):
    """
    times: (n_times,)
    unproc/proc: (n_channels, n_times)
    ch_names: list[str] (n_channels,)
    offset_step: 通道间距(单位同数据，比如µV)。None则自动估计
    """
    unproc = np.asarray(unproc)
    proc   = np.asarray(proc)
    assert unproc.shape == proc.shape, "unproc/proc shape must match"
    n_ch, n_t = unproc.shape

    if ch_names is None:
        ch_names = [f"Ch{i+1}" for i in range(n_ch)]

    # 自动估计一个“看起来舒服”的通道间距
    if offset_step is None:
        # 用整体的robust振幅估计（避免被极端artifact影响）
        amp = np.nanpercentile(np.abs(unproc), 95)
        offset_step = amp * 2.5 if amp > 0 else 50.0

    # 让第1个通道在最上面
    offsets = np.arange(n_ch)[::-1] * offset_step

    fig, ax = plt.subplots(1, 1, figsize=(16, 8), constrained_layout=True)

    for i in range(n_ch):
        y0 = offsets[i]
        ax.plot(times, unproc[i] + y0, color="k", lw=lw, alpha=alpha_unproc)
        ax.plot(times, proc[i]   + y0, color="r", lw=lw, alpha=alpha_proc)

    ax.set_yticks(offsets)
    ax.set_yticklabels(ch_names)
    ax.set_xlabel("Time (s)")
    ax.set_title("Black = unprocessed, Red = processed")
    ax.margins(x=0)
    return fig, ax
"""
用法：
- fig, ax = plot_processed_vs_unprocessed(times, unprocessed, processed, ch_names)
- plt.show()
"""