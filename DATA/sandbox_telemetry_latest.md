# sandbox_telemetry_parse — 2026-12-18 18:57:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6055864 lines=13144
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5906 |
| `process_role_sample` | 5906 |
| `store_fuse_start` | 1322 |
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
| `chromeBrowserPssKb` | {'int': 5906} |
| `chromeGpuPssKb` | {'int': 5906} |
| `chromeOtherPssKb` | {'int': 5906} |
| `chromeProcesses` | {'int': 5906} |
| `chromeProfiles` | {'int': 5906} |
| `chromeRendererMaxPssKb` | {'int': 5906} |
| `chromeRendererPssKb` | {'int': 5906} |
| `chromeRenderers` | {'int': 5906} |
| `chromeTabs` | {'int': 5906} |
| `chromeTabsProbedProfiles` | {'int': 5906} |
| `chromeUtilityPssKb` | {'int': 5906} |
| `desktopPssKb` | {'int': 5906} |
| `hostPssKb` | {'int': 5906} |
| `kind` | {'str': 5906} |
| `memAvailableKb` | {'int': 5906} |
| `memTotalKb` | {'int': 5906} |
| `otherPssKb` | {'int': 5906} |
| `processes` | {'int': 5906} |
| `pssFallbackProcesses` | {'int': 5906} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5906} |
| `boundedLogPssKb` | {'int': 5906} |
| `boxNodeOtherPssKb` | {'int': 5906} |
| `cookiePersistPssKb` | {'int': 5906} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5906} |
| `execDaemonWindowProcesses` | {'int': 5906} |
| `execDaemonWindowPssKb` | {'int': 5906} |
| `kind` | {'str': 5906} |
| `playwrightServerPssKb` | {'int': 5906} |
| `playwrightWorkerPssKb` | {'int': 5906} |
| `sandHostPssKb` | {'int': 5906} |
| `sessionSyncPssKb` | {'int': 5906} |
| `supervisorPssKb` | {'int': 5906} |
| `uaGovernorPssKb` | {'int': 5906} |
| `unrecognizedNodeProcesses` | {'int': 5906} |
| `unrecognizedNodePssKb` | {'int': 5906} |
| `webBotAuthPssKb` | {'int': 5906} |
| `windowRouterPssKb` | {'int': 5906} |
| `xfcePanelPssKb` | {'int': 5906} |
| `xvfbPssKb` | {'int': 5906} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1322} |
| `kind` | {'str': 1322} |
| `source` | {'str': 1322} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5906 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
