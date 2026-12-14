# sandbox_telemetry_parse — 2026-12-14 23:07:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2008958 lines=4425
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1961 |
| `process_role_sample` | 1961 |
| `store_fuse_start` | 495 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1961} |
| `chromeGpuPssKb` | {'int': 1961} |
| `chromeOtherPssKb` | {'int': 1961} |
| `chromeProcesses` | {'int': 1961} |
| `chromeProfiles` | {'int': 1961} |
| `chromeRendererMaxPssKb` | {'int': 1961} |
| `chromeRendererPssKb` | {'int': 1961} |
| `chromeRenderers` | {'int': 1961} |
| `chromeTabs` | {'int': 1961} |
| `chromeTabsProbedProfiles` | {'int': 1961} |
| `chromeUtilityPssKb` | {'int': 1961} |
| `desktopPssKb` | {'int': 1961} |
| `hostPssKb` | {'int': 1961} |
| `kind` | {'str': 1961} |
| `memAvailableKb` | {'int': 1961} |
| `memTotalKb` | {'int': 1961} |
| `otherPssKb` | {'int': 1961} |
| `processes` | {'int': 1961} |
| `pssFallbackProcesses` | {'int': 1961} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1961} |
| `boundedLogPssKb` | {'int': 1961} |
| `boxNodeOtherPssKb` | {'int': 1961} |
| `cookiePersistPssKb` | {'int': 1961} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1961} |
| `execDaemonWindowProcesses` | {'int': 1961} |
| `execDaemonWindowPssKb` | {'int': 1961} |
| `kind` | {'str': 1961} |
| `playwrightServerPssKb` | {'int': 1961} |
| `playwrightWorkerPssKb` | {'int': 1961} |
| `sandHostPssKb` | {'int': 1961} |
| `sessionSyncPssKb` | {'int': 1961} |
| `supervisorPssKb` | {'int': 1961} |
| `uaGovernorPssKb` | {'int': 1961} |
| `unrecognizedNodeProcesses` | {'int': 1961} |
| `unrecognizedNodePssKb` | {'int': 1961} |
| `webBotAuthPssKb` | {'int': 1961} |
| `windowRouterPssKb` | {'int': 1961} |
| `xfcePanelPssKb` | {'int': 1961} |
| `xvfbPssKb` | {'int': 1961} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 495} |
| `kind` | {'str': 495} |
| `source` | {'str': 495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1961 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
