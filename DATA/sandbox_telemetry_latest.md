# sandbox_telemetry_parse — 2026-12-22 00:03:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7047633 lines=15281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6877 |
| `process_role_sample` | 6877 |
| `store_fuse_start` | 1515 |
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
| `chromeBrowserPssKb` | {'int': 6877} |
| `chromeGpuPssKb` | {'int': 6877} |
| `chromeOtherPssKb` | {'int': 6877} |
| `chromeProcesses` | {'int': 6877} |
| `chromeProfiles` | {'int': 6877} |
| `chromeRendererMaxPssKb` | {'int': 6877} |
| `chromeRendererPssKb` | {'int': 6877} |
| `chromeRenderers` | {'int': 6877} |
| `chromeTabs` | {'int': 6877} |
| `chromeTabsProbedProfiles` | {'int': 6877} |
| `chromeUtilityPssKb` | {'int': 6877} |
| `desktopPssKb` | {'int': 6877} |
| `hostPssKb` | {'int': 6877} |
| `kind` | {'str': 6877} |
| `memAvailableKb` | {'int': 6877} |
| `memTotalKb` | {'int': 6877} |
| `otherPssKb` | {'int': 6877} |
| `processes` | {'int': 6877} |
| `pssFallbackProcesses` | {'int': 6877} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6877} |
| `boundedLogPssKb` | {'int': 6877} |
| `boxNodeOtherPssKb` | {'int': 6877} |
| `cookiePersistPssKb` | {'int': 6877} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6877} |
| `execDaemonWindowProcesses` | {'int': 6877} |
| `execDaemonWindowPssKb` | {'int': 6877} |
| `kind` | {'str': 6877} |
| `playwrightServerPssKb` | {'int': 6877} |
| `playwrightWorkerPssKb` | {'int': 6877} |
| `sandHostPssKb` | {'int': 6877} |
| `sessionSyncPssKb` | {'int': 6877} |
| `supervisorPssKb` | {'int': 6877} |
| `uaGovernorPssKb` | {'int': 6877} |
| `unrecognizedNodeProcesses` | {'int': 6877} |
| `unrecognizedNodePssKb` | {'int': 6877} |
| `webBotAuthPssKb` | {'int': 6877} |
| `windowRouterPssKb` | {'int': 6877} |
| `xfcePanelPssKb` | {'int': 6877} |
| `xvfbPssKb` | {'int': 6877} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1515} |
| `kind` | {'str': 1515} |
| `source` | {'str': 1515} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6877 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
