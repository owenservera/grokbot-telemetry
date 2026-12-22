# sandbox_telemetry_parse — 2026-12-22 13:24:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7592477 lines=16469
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7408 |
| `process_role_sample` | 7408 |
| `store_fuse_start` | 1641 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7408} |
| `chromeGpuPssKb` | {'int': 7408} |
| `chromeOtherPssKb` | {'int': 7408} |
| `chromeProcesses` | {'int': 7408} |
| `chromeProfiles` | {'int': 7408} |
| `chromeRendererMaxPssKb` | {'int': 7408} |
| `chromeRendererPssKb` | {'int': 7408} |
| `chromeRenderers` | {'int': 7408} |
| `chromeTabs` | {'int': 7408} |
| `chromeTabsProbedProfiles` | {'int': 7408} |
| `chromeUtilityPssKb` | {'int': 7408} |
| `desktopPssKb` | {'int': 7408} |
| `hostPssKb` | {'int': 7408} |
| `kind` | {'str': 7408} |
| `memAvailableKb` | {'int': 7408} |
| `memTotalKb` | {'int': 7408} |
| `otherPssKb` | {'int': 7408} |
| `processes` | {'int': 7408} |
| `pssFallbackProcesses` | {'int': 7408} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7408} |
| `boundedLogPssKb` | {'int': 7408} |
| `boxNodeOtherPssKb` | {'int': 7408} |
| `cookiePersistPssKb` | {'int': 7408} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7408} |
| `execDaemonWindowProcesses` | {'int': 7408} |
| `execDaemonWindowPssKb` | {'int': 7408} |
| `kind` | {'str': 7408} |
| `playwrightServerPssKb` | {'int': 7408} |
| `playwrightWorkerPssKb` | {'int': 7408} |
| `sandHostPssKb` | {'int': 7408} |
| `sessionSyncPssKb` | {'int': 7408} |
| `supervisorPssKb` | {'int': 7408} |
| `uaGovernorPssKb` | {'int': 7408} |
| `unrecognizedNodeProcesses` | {'int': 7408} |
| `unrecognizedNodePssKb` | {'int': 7408} |
| `webBotAuthPssKb` | {'int': 7408} |
| `windowRouterPssKb` | {'int': 7408} |
| `xfcePanelPssKb` | {'int': 7408} |
| `xvfbPssKb` | {'int': 7408} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1641} |
| `kind` | {'str': 1641} |
| `source` | {'str': 1641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7408 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
