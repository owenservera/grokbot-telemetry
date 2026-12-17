# sandbox_telemetry_parse — 2026-12-17 11:27:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4688998 lines=10185
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4572 |
| `process_role_sample` | 4572 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4572} |
| `chromeGpuPssKb` | {'int': 4572} |
| `chromeOtherPssKb` | {'int': 4572} |
| `chromeProcesses` | {'int': 4572} |
| `chromeProfiles` | {'int': 4572} |
| `chromeRendererMaxPssKb` | {'int': 4572} |
| `chromeRendererPssKb` | {'int': 4572} |
| `chromeRenderers` | {'int': 4572} |
| `chromeTabs` | {'int': 4572} |
| `chromeTabsProbedProfiles` | {'int': 4572} |
| `chromeUtilityPssKb` | {'int': 4572} |
| `desktopPssKb` | {'int': 4572} |
| `hostPssKb` | {'int': 4572} |
| `kind` | {'str': 4572} |
| `memAvailableKb` | {'int': 4572} |
| `memTotalKb` | {'int': 4572} |
| `otherPssKb` | {'int': 4572} |
| `processes` | {'int': 4572} |
| `pssFallbackProcesses` | {'int': 4572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4572} |
| `boundedLogPssKb` | {'int': 4572} |
| `boxNodeOtherPssKb` | {'int': 4572} |
| `cookiePersistPssKb` | {'int': 4572} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4572} |
| `execDaemonWindowProcesses` | {'int': 4572} |
| `execDaemonWindowPssKb` | {'int': 4572} |
| `kind` | {'str': 4572} |
| `playwrightServerPssKb` | {'int': 4572} |
| `playwrightWorkerPssKb` | {'int': 4572} |
| `sandHostPssKb` | {'int': 4572} |
| `sessionSyncPssKb` | {'int': 4572} |
| `supervisorPssKb` | {'int': 4572} |
| `uaGovernorPssKb` | {'int': 4572} |
| `unrecognizedNodeProcesses` | {'int': 4572} |
| `unrecognizedNodePssKb` | {'int': 4572} |
| `webBotAuthPssKb` | {'int': 4572} |
| `windowRouterPssKb` | {'int': 4572} |
| `xfcePanelPssKb` | {'int': 4572} |
| `xvfbPssKb` | {'int': 4572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
