# sandbox_telemetry_parse — 2026-12-15 17:48:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2814709 lines=6175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2745 |
| `process_role_sample` | 2745 |
| `store_fuse_start` | 675 |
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
| `chromeBrowserPssKb` | {'int': 2745} |
| `chromeGpuPssKb` | {'int': 2745} |
| `chromeOtherPssKb` | {'int': 2745} |
| `chromeProcesses` | {'int': 2745} |
| `chromeProfiles` | {'int': 2745} |
| `chromeRendererMaxPssKb` | {'int': 2745} |
| `chromeRendererPssKb` | {'int': 2745} |
| `chromeRenderers` | {'int': 2745} |
| `chromeTabs` | {'int': 2745} |
| `chromeTabsProbedProfiles` | {'int': 2745} |
| `chromeUtilityPssKb` | {'int': 2745} |
| `desktopPssKb` | {'int': 2745} |
| `hostPssKb` | {'int': 2745} |
| `kind` | {'str': 2745} |
| `memAvailableKb` | {'int': 2745} |
| `memTotalKb` | {'int': 2745} |
| `otherPssKb` | {'int': 2745} |
| `processes` | {'int': 2745} |
| `pssFallbackProcesses` | {'int': 2745} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2745} |
| `boundedLogPssKb` | {'int': 2745} |
| `boxNodeOtherPssKb` | {'int': 2745} |
| `cookiePersistPssKb` | {'int': 2745} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2745} |
| `execDaemonWindowProcesses` | {'int': 2745} |
| `execDaemonWindowPssKb` | {'int': 2745} |
| `kind` | {'str': 2745} |
| `playwrightServerPssKb` | {'int': 2745} |
| `playwrightWorkerPssKb` | {'int': 2745} |
| `sandHostPssKb` | {'int': 2745} |
| `sessionSyncPssKb` | {'int': 2745} |
| `supervisorPssKb` | {'int': 2745} |
| `uaGovernorPssKb` | {'int': 2745} |
| `unrecognizedNodeProcesses` | {'int': 2745} |
| `unrecognizedNodePssKb` | {'int': 2745} |
| `webBotAuthPssKb` | {'int': 2745} |
| `windowRouterPssKb` | {'int': 2745} |
| `xfcePanelPssKb` | {'int': 2745} |
| `xvfbPssKb` | {'int': 2745} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 675} |
| `kind` | {'str': 675} |
| `source` | {'str': 675} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2745 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
