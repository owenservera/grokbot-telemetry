# sandbox_telemetry_parse — 2026-12-22 20:56:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7899154 lines=17136
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7706 |
| `process_role_sample` | 7706 |
| `store_fuse_start` | 1712 |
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
| `chromeBrowserPssKb` | {'int': 7706} |
| `chromeGpuPssKb` | {'int': 7706} |
| `chromeOtherPssKb` | {'int': 7706} |
| `chromeProcesses` | {'int': 7706} |
| `chromeProfiles` | {'int': 7706} |
| `chromeRendererMaxPssKb` | {'int': 7706} |
| `chromeRendererPssKb` | {'int': 7706} |
| `chromeRenderers` | {'int': 7706} |
| `chromeTabs` | {'int': 7706} |
| `chromeTabsProbedProfiles` | {'int': 7706} |
| `chromeUtilityPssKb` | {'int': 7706} |
| `desktopPssKb` | {'int': 7706} |
| `hostPssKb` | {'int': 7706} |
| `kind` | {'str': 7706} |
| `memAvailableKb` | {'int': 7706} |
| `memTotalKb` | {'int': 7706} |
| `otherPssKb` | {'int': 7706} |
| `processes` | {'int': 7706} |
| `pssFallbackProcesses` | {'int': 7706} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7706} |
| `boundedLogPssKb` | {'int': 7706} |
| `boxNodeOtherPssKb` | {'int': 7706} |
| `cookiePersistPssKb` | {'int': 7706} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7706} |
| `execDaemonWindowProcesses` | {'int': 7706} |
| `execDaemonWindowPssKb` | {'int': 7706} |
| `kind` | {'str': 7706} |
| `playwrightServerPssKb` | {'int': 7706} |
| `playwrightWorkerPssKb` | {'int': 7706} |
| `sandHostPssKb` | {'int': 7706} |
| `sessionSyncPssKb` | {'int': 7706} |
| `supervisorPssKb` | {'int': 7706} |
| `uaGovernorPssKb` | {'int': 7706} |
| `unrecognizedNodeProcesses` | {'int': 7706} |
| `unrecognizedNodePssKb` | {'int': 7706} |
| `webBotAuthPssKb` | {'int': 7706} |
| `windowRouterPssKb` | {'int': 7706} |
| `xfcePanelPssKb` | {'int': 7706} |
| `xvfbPssKb` | {'int': 7706} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1712} |
| `kind` | {'str': 1712} |
| `source` | {'str': 1712} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7706 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
