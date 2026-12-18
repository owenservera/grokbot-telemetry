# sandbox_telemetry_parse — 2026-12-18 10:26:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5713194 lines=12389
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5572 |
| `process_role_sample` | 5572 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5572} |
| `chromeGpuPssKb` | {'int': 5572} |
| `chromeOtherPssKb` | {'int': 5572} |
| `chromeProcesses` | {'int': 5572} |
| `chromeProfiles` | {'int': 5572} |
| `chromeRendererMaxPssKb` | {'int': 5572} |
| `chromeRendererPssKb` | {'int': 5572} |
| `chromeRenderers` | {'int': 5572} |
| `chromeTabs` | {'int': 5572} |
| `chromeTabsProbedProfiles` | {'int': 5572} |
| `chromeUtilityPssKb` | {'int': 5572} |
| `desktopPssKb` | {'int': 5572} |
| `hostPssKb` | {'int': 5572} |
| `kind` | {'str': 5572} |
| `memAvailableKb` | {'int': 5572} |
| `memTotalKb` | {'int': 5572} |
| `otherPssKb` | {'int': 5572} |
| `processes` | {'int': 5572} |
| `pssFallbackProcesses` | {'int': 5572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5572} |
| `boundedLogPssKb` | {'int': 5572} |
| `boxNodeOtherPssKb` | {'int': 5572} |
| `cookiePersistPssKb` | {'int': 5572} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5572} |
| `execDaemonWindowProcesses` | {'int': 5572} |
| `execDaemonWindowPssKb` | {'int': 5572} |
| `kind` | {'str': 5572} |
| `playwrightServerPssKb` | {'int': 5572} |
| `playwrightWorkerPssKb` | {'int': 5572} |
| `sandHostPssKb` | {'int': 5572} |
| `sessionSyncPssKb` | {'int': 5572} |
| `supervisorPssKb` | {'int': 5572} |
| `uaGovernorPssKb` | {'int': 5572} |
| `unrecognizedNodeProcesses` | {'int': 5572} |
| `unrecognizedNodePssKb` | {'int': 5572} |
| `webBotAuthPssKb` | {'int': 5572} |
| `windowRouterPssKb` | {'int': 5572} |
| `xfcePanelPssKb` | {'int': 5572} |
| `xvfbPssKb` | {'int': 5572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
