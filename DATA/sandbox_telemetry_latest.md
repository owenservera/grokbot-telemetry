# sandbox_telemetry_parse — 2026-12-18 18:28:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6036343 lines=13101
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5887 |
| `process_role_sample` | 5887 |
| `store_fuse_start` | 1317 |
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
| `chromeBrowserPssKb` | {'int': 5887} |
| `chromeGpuPssKb` | {'int': 5887} |
| `chromeOtherPssKb` | {'int': 5887} |
| `chromeProcesses` | {'int': 5887} |
| `chromeProfiles` | {'int': 5887} |
| `chromeRendererMaxPssKb` | {'int': 5887} |
| `chromeRendererPssKb` | {'int': 5887} |
| `chromeRenderers` | {'int': 5887} |
| `chromeTabs` | {'int': 5887} |
| `chromeTabsProbedProfiles` | {'int': 5887} |
| `chromeUtilityPssKb` | {'int': 5887} |
| `desktopPssKb` | {'int': 5887} |
| `hostPssKb` | {'int': 5887} |
| `kind` | {'str': 5887} |
| `memAvailableKb` | {'int': 5887} |
| `memTotalKb` | {'int': 5887} |
| `otherPssKb` | {'int': 5887} |
| `processes` | {'int': 5887} |
| `pssFallbackProcesses` | {'int': 5887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5887} |
| `boundedLogPssKb` | {'int': 5887} |
| `boxNodeOtherPssKb` | {'int': 5887} |
| `cookiePersistPssKb` | {'int': 5887} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5887} |
| `execDaemonWindowProcesses` | {'int': 5887} |
| `execDaemonWindowPssKb` | {'int': 5887} |
| `kind` | {'str': 5887} |
| `playwrightServerPssKb` | {'int': 5887} |
| `playwrightWorkerPssKb` | {'int': 5887} |
| `sandHostPssKb` | {'int': 5887} |
| `sessionSyncPssKb` | {'int': 5887} |
| `supervisorPssKb` | {'int': 5887} |
| `uaGovernorPssKb` | {'int': 5887} |
| `unrecognizedNodeProcesses` | {'int': 5887} |
| `unrecognizedNodePssKb` | {'int': 5887} |
| `webBotAuthPssKb` | {'int': 5887} |
| `windowRouterPssKb` | {'int': 5887} |
| `xfcePanelPssKb` | {'int': 5887} |
| `xvfbPssKb` | {'int': 5887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1317} |
| `kind` | {'str': 1317} |
| `source` | {'str': 1317} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
