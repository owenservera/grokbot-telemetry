# sandbox_telemetry_parse — 2026-12-22 21:06:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7905368 lines=17150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7712 |
| `process_role_sample` | 7712 |
| `store_fuse_start` | 1714 |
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
| `chromeBrowserPssKb` | {'int': 7712} |
| `chromeGpuPssKb` | {'int': 7712} |
| `chromeOtherPssKb` | {'int': 7712} |
| `chromeProcesses` | {'int': 7712} |
| `chromeProfiles` | {'int': 7712} |
| `chromeRendererMaxPssKb` | {'int': 7712} |
| `chromeRendererPssKb` | {'int': 7712} |
| `chromeRenderers` | {'int': 7712} |
| `chromeTabs` | {'int': 7712} |
| `chromeTabsProbedProfiles` | {'int': 7712} |
| `chromeUtilityPssKb` | {'int': 7712} |
| `desktopPssKb` | {'int': 7712} |
| `hostPssKb` | {'int': 7712} |
| `kind` | {'str': 7712} |
| `memAvailableKb` | {'int': 7712} |
| `memTotalKb` | {'int': 7712} |
| `otherPssKb` | {'int': 7712} |
| `processes` | {'int': 7712} |
| `pssFallbackProcesses` | {'int': 7712} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7712} |
| `boundedLogPssKb` | {'int': 7712} |
| `boxNodeOtherPssKb` | {'int': 7712} |
| `cookiePersistPssKb` | {'int': 7712} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7712} |
| `execDaemonWindowProcesses` | {'int': 7712} |
| `execDaemonWindowPssKb` | {'int': 7712} |
| `kind` | {'str': 7712} |
| `playwrightServerPssKb` | {'int': 7712} |
| `playwrightWorkerPssKb` | {'int': 7712} |
| `sandHostPssKb` | {'int': 7712} |
| `sessionSyncPssKb` | {'int': 7712} |
| `supervisorPssKb` | {'int': 7712} |
| `uaGovernorPssKb` | {'int': 7712} |
| `unrecognizedNodeProcesses` | {'int': 7712} |
| `unrecognizedNodePssKb` | {'int': 7712} |
| `webBotAuthPssKb` | {'int': 7712} |
| `windowRouterPssKb` | {'int': 7712} |
| `xfcePanelPssKb` | {'int': 7712} |
| `xvfbPssKb` | {'int': 7712} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1714} |
| `kind` | {'str': 1714} |
| `source` | {'str': 1714} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7712 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
