# sandbox_telemetry_parse — 2026-12-23 06:34:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8302784 lines=18005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8099 |
| `process_role_sample` | 8099 |
| `store_fuse_start` | 1795 |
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
| `chromeBrowserPssKb` | {'int': 8099} |
| `chromeGpuPssKb` | {'int': 8099} |
| `chromeOtherPssKb` | {'int': 8099} |
| `chromeProcesses` | {'int': 8099} |
| `chromeProfiles` | {'int': 8099} |
| `chromeRendererMaxPssKb` | {'int': 8099} |
| `chromeRendererPssKb` | {'int': 8099} |
| `chromeRenderers` | {'int': 8099} |
| `chromeTabs` | {'int': 8099} |
| `chromeTabsProbedProfiles` | {'int': 8099} |
| `chromeUtilityPssKb` | {'int': 8099} |
| `desktopPssKb` | {'int': 8099} |
| `hostPssKb` | {'int': 8099} |
| `kind` | {'str': 8099} |
| `memAvailableKb` | {'int': 8099} |
| `memTotalKb` | {'int': 8099} |
| `otherPssKb` | {'int': 8099} |
| `processes` | {'int': 8099} |
| `pssFallbackProcesses` | {'int': 8099} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8099} |
| `boundedLogPssKb` | {'int': 8099} |
| `boxNodeOtherPssKb` | {'int': 8099} |
| `cookiePersistPssKb` | {'int': 8099} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8099} |
| `execDaemonWindowProcesses` | {'int': 8099} |
| `execDaemonWindowPssKb` | {'int': 8099} |
| `kind` | {'str': 8099} |
| `playwrightServerPssKb` | {'int': 8099} |
| `playwrightWorkerPssKb` | {'int': 8099} |
| `sandHostPssKb` | {'int': 8099} |
| `sessionSyncPssKb` | {'int': 8099} |
| `supervisorPssKb` | {'int': 8099} |
| `uaGovernorPssKb` | {'int': 8099} |
| `unrecognizedNodeProcesses` | {'int': 8099} |
| `unrecognizedNodePssKb` | {'int': 8099} |
| `webBotAuthPssKb` | {'int': 8099} |
| `windowRouterPssKb` | {'int': 8099} |
| `xfcePanelPssKb` | {'int': 8099} |
| `xvfbPssKb` | {'int': 8099} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1795} |
| `kind` | {'str': 1795} |
| `source` | {'str': 1795} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8099 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
