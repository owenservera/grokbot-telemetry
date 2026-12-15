# sandbox_telemetry_parse — 2026-12-15 22:17:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3020606 lines=6612
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2946 |
| `process_role_sample` | 2946 |
| `store_fuse_start` | 710 |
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
| `chromeBrowserPssKb` | {'int': 2946} |
| `chromeGpuPssKb` | {'int': 2946} |
| `chromeOtherPssKb` | {'int': 2946} |
| `chromeProcesses` | {'int': 2946} |
| `chromeProfiles` | {'int': 2946} |
| `chromeRendererMaxPssKb` | {'int': 2946} |
| `chromeRendererPssKb` | {'int': 2946} |
| `chromeRenderers` | {'int': 2946} |
| `chromeTabs` | {'int': 2946} |
| `chromeTabsProbedProfiles` | {'int': 2946} |
| `chromeUtilityPssKb` | {'int': 2946} |
| `desktopPssKb` | {'int': 2946} |
| `hostPssKb` | {'int': 2946} |
| `kind` | {'str': 2946} |
| `memAvailableKb` | {'int': 2946} |
| `memTotalKb` | {'int': 2946} |
| `otherPssKb` | {'int': 2946} |
| `processes` | {'int': 2946} |
| `pssFallbackProcesses` | {'int': 2946} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2946} |
| `boundedLogPssKb` | {'int': 2946} |
| `boxNodeOtherPssKb` | {'int': 2946} |
| `cookiePersistPssKb` | {'int': 2946} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2946} |
| `execDaemonWindowProcesses` | {'int': 2946} |
| `execDaemonWindowPssKb` | {'int': 2946} |
| `kind` | {'str': 2946} |
| `playwrightServerPssKb` | {'int': 2946} |
| `playwrightWorkerPssKb` | {'int': 2946} |
| `sandHostPssKb` | {'int': 2946} |
| `sessionSyncPssKb` | {'int': 2946} |
| `supervisorPssKb` | {'int': 2946} |
| `uaGovernorPssKb` | {'int': 2946} |
| `unrecognizedNodeProcesses` | {'int': 2946} |
| `unrecognizedNodePssKb` | {'int': 2946} |
| `webBotAuthPssKb` | {'int': 2946} |
| `windowRouterPssKb` | {'int': 2946} |
| `xfcePanelPssKb` | {'int': 2946} |
| `xvfbPssKb` | {'int': 2946} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 710} |
| `kind` | {'str': 710} |
| `source` | {'str': 710} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2946 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
