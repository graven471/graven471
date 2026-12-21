<img src="./graven471_banner.svg" width="100%" alt="graven471 — networking, systems and graphics" />

<p align="center">
  <code>C</code> · <code>C++23</code> · <code>Rust</code> · <code>x86-64</code> · <code>Linux</code> · <code>Vulkan</code>
</p>

<p>I'm a self-taught systems programmer working mostly in C on <strong>low-level networking</strong> and low-latency media. I also write graphics code in C++ and systems tools in Rust.</p>

<p>Merged PR · <a href="https://github.com/smoltcp-rs/smoltcp/pull/1281">smoltcp #1281</a> — Parse NTP server addresses from DHCPv4 option 42.</p>

<img src="./divider.svg" width="100%" alt="" />

<table>
  <tr>
    <td width="50%" valign="top"><strong>⇄ &nbsp; Networking</strong><br/>Kernel bypass, RX/TX queues and packet buffers</td>
    <td width="50%" valign="top"><strong>⌗ &nbsp; e1000 driver</strong><br/>MMIO registers, DMA descriptor rings and interrupt handling</td>
  </tr>
  <tr>
    <td valign="top"><strong>◈ &nbsp; Systems</strong><br/>Allocators, memory ordering and ABI boundaries</td>
    <td valign="top"><strong>⊞ &nbsp; Architecture</strong><br/>Cache locality, SIMD and x86-64 instruction decoding</td>
  </tr>
  <tr>
    <td valign="top"><strong>◇ &nbsp; Graphics</strong><br/>Vulkan synchronization, GPU memory and SPIR-V</td>
    <td valign="top"><strong>▷ &nbsp; Media</strong><br/>Native codecs, frame pacing and GPU acceleration</td>
  </tr>
</table>

<h3>Currently exploring</h3>

<ul>
  <li>When is copying a packet cheaper than holding on to an AF_XDP buffer?</li>
  <li>When does batching packets save enough CPU time to justify the extra latency?</li>
  <li>How much jitter can a receiver absorb before it misses a frame deadline?</li>
</ul>

<h3>From NIC to decoder</h3>

<img src="./packet-path.svg" width="100%" alt="Simplified media receive path from the NIC through the RX ring and frame reassembly to the decoder" />

<p>I trace where each packet waits, who owns its buffer and when the NIC can reuse it.</p>

<p align="center">
  <sub>Arch Linux &nbsp; / &nbsp; Gentoo &nbsp; · &nbsp; Neovim &nbsp; · &nbsp; tmux &nbsp; · &nbsp; GDB &nbsp; · &nbsp; RenderDoc</sub>
</p>

<img src="./waveform.svg" width="100%" alt="Digital signal encoding graven471 in ASCII" />

<p align="center"><sub>build &nbsp; · &nbsp; break &nbsp; · &nbsp; inspect &nbsp; · &nbsp; understand &nbsp; · &nbsp; repeat</sub></p>
