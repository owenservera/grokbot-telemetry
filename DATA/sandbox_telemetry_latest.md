# sandbox_telemetry_parse — 2026-12-16 21:47:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4053211 lines=8827
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3952 |
| `process_role_sample` | 3952 |
| `store_fuse_start` | 913 |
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
| `chromeBrowserPssKb` | {'int': 3952} |
| `chromeGpuPssKb` | {'int': 3952} |
| `chromeOtherPssKb` | {'int': 3952} |
| `chromeProcesses` | {'int': 3952} |
| `chromeProfiles` | {'int': 3952} |
| `chromeRendererMaxPssKb` | {'int': 3952} |
| `chromeRendererPssKb` | {'int': 3952} |
| `chromeRenderers` | {'int': 3952} |
| `chromeTabs` | {'int': 3952} |
| `chromeTabsProbedProfiles` | {'int': 3952} |
| `chromeUtilityPssKb` | {'int': 3952} |
| `desktopPssKb` | {'int': 3952} |
| `hostPssKb` | {'int': 3952} |
| `kind` | {'str': 3952} |
| `memAvailableKb` | {'int': 3952} |
| `memTotalKb` | {'int': 3952} |
| `otherPssKb` | {'int': 3952} |
| `processes` | {'int': 3952} |
| `pssFallbackProcesses` | {'int': 3952} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3952} |
| `boundedLogPssKb` | {'int': 3952} |
| `boxNodeOtherPssKb` | {'int': 3952} |
| `cookiePersistPssKb` | {'int': 3952} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3952} |
| `execDaemonWindowProcesses` | {'int': 3952} |
| `execDaemonWindowPssKb` | {'int': 3952} |
| `kind` | {'str': 3952} |
| `playwrightServerPssKb` | {'int': 3952} |
| `playwrightWorkerPssKb` | {'int': 3952} |
| `sandHostPssKb` | {'int': 3952} |
| `sessionSyncPssKb` | {'int': 3952} |
| `supervisorPssKb` | {'int': 3952} |
| `uaGovernorPssKb` | {'int': 3952} |
| `unrecognizedNodeProcesses` | {'int': 3952} |
| `unrecognizedNodePssKb` | {'int': 3952} |
| `webBotAuthPssKb` | {'int': 3952} |
| `windowRouterPssKb` | {'int': 3952} |
| `xfcePanelPssKb` | {'int': 3952} |
| `xvfbPssKb` | {'int': 3952} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 913} |
| `kind` | {'str': 913} |
| `source` | {'str': 913} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3952 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
