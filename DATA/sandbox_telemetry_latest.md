# sandbox_telemetry_parse — 2026-12-16 17:07:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3841959 lines=8376
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3746 |
| `process_role_sample` | 3746 |
| `store_fuse_start` | 874 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3746} |
| `chromeGpuPssKb` | {'int': 3746} |
| `chromeOtherPssKb` | {'int': 3746} |
| `chromeProcesses` | {'int': 3746} |
| `chromeProfiles` | {'int': 3746} |
| `chromeRendererMaxPssKb` | {'int': 3746} |
| `chromeRendererPssKb` | {'int': 3746} |
| `chromeRenderers` | {'int': 3746} |
| `chromeTabs` | {'int': 3746} |
| `chromeTabsProbedProfiles` | {'int': 3746} |
| `chromeUtilityPssKb` | {'int': 3746} |
| `desktopPssKb` | {'int': 3746} |
| `hostPssKb` | {'int': 3746} |
| `kind` | {'str': 3746} |
| `memAvailableKb` | {'int': 3746} |
| `memTotalKb` | {'int': 3746} |
| `otherPssKb` | {'int': 3746} |
| `processes` | {'int': 3746} |
| `pssFallbackProcesses` | {'int': 3746} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3746} |
| `boundedLogPssKb` | {'int': 3746} |
| `boxNodeOtherPssKb` | {'int': 3746} |
| `cookiePersistPssKb` | {'int': 3746} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3746} |
| `execDaemonWindowProcesses` | {'int': 3746} |
| `execDaemonWindowPssKb` | {'int': 3746} |
| `kind` | {'str': 3746} |
| `playwrightServerPssKb` | {'int': 3746} |
| `playwrightWorkerPssKb` | {'int': 3746} |
| `sandHostPssKb` | {'int': 3746} |
| `sessionSyncPssKb` | {'int': 3746} |
| `supervisorPssKb` | {'int': 3746} |
| `uaGovernorPssKb` | {'int': 3746} |
| `unrecognizedNodeProcesses` | {'int': 3746} |
| `unrecognizedNodePssKb` | {'int': 3746} |
| `webBotAuthPssKb` | {'int': 3746} |
| `windowRouterPssKb` | {'int': 3746} |
| `xfcePanelPssKb` | {'int': 3746} |
| `xvfbPssKb` | {'int': 3746} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3746 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
