# sandbox_telemetry_parse — 2026-12-22 08:02:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7380433 lines=16007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7202 |
| `process_role_sample` | 7202 |
| `store_fuse_start` | 1591 |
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
| `chromeBrowserPssKb` | {'int': 7202} |
| `chromeGpuPssKb` | {'int': 7202} |
| `chromeOtherPssKb` | {'int': 7202} |
| `chromeProcesses` | {'int': 7202} |
| `chromeProfiles` | {'int': 7202} |
| `chromeRendererMaxPssKb` | {'int': 7202} |
| `chromeRendererPssKb` | {'int': 7202} |
| `chromeRenderers` | {'int': 7202} |
| `chromeTabs` | {'int': 7202} |
| `chromeTabsProbedProfiles` | {'int': 7202} |
| `chromeUtilityPssKb` | {'int': 7202} |
| `desktopPssKb` | {'int': 7202} |
| `hostPssKb` | {'int': 7202} |
| `kind` | {'str': 7202} |
| `memAvailableKb` | {'int': 7202} |
| `memTotalKb` | {'int': 7202} |
| `otherPssKb` | {'int': 7202} |
| `processes` | {'int': 7202} |
| `pssFallbackProcesses` | {'int': 7202} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7202} |
| `boundedLogPssKb` | {'int': 7202} |
| `boxNodeOtherPssKb` | {'int': 7202} |
| `cookiePersistPssKb` | {'int': 7202} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7202} |
| `execDaemonWindowProcesses` | {'int': 7202} |
| `execDaemonWindowPssKb` | {'int': 7202} |
| `kind` | {'str': 7202} |
| `playwrightServerPssKb` | {'int': 7202} |
| `playwrightWorkerPssKb` | {'int': 7202} |
| `sandHostPssKb` | {'int': 7202} |
| `sessionSyncPssKb` | {'int': 7202} |
| `supervisorPssKb` | {'int': 7202} |
| `uaGovernorPssKb` | {'int': 7202} |
| `unrecognizedNodeProcesses` | {'int': 7202} |
| `unrecognizedNodePssKb` | {'int': 7202} |
| `webBotAuthPssKb` | {'int': 7202} |
| `windowRouterPssKb` | {'int': 7202} |
| `xfcePanelPssKb` | {'int': 7202} |
| `xvfbPssKb` | {'int': 7202} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1591} |
| `kind` | {'str': 1591} |
| `source` | {'str': 1591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7202 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
