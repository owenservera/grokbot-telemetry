# sandbox_telemetry_parse — 2026-12-18 22:54:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6225293 lines=13509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6072 |
| `process_role_sample` | 6072 |
| `store_fuse_start` | 1355 |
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
| `chromeBrowserPssKb` | {'int': 6072} |
| `chromeGpuPssKb` | {'int': 6072} |
| `chromeOtherPssKb` | {'int': 6072} |
| `chromeProcesses` | {'int': 6072} |
| `chromeProfiles` | {'int': 6072} |
| `chromeRendererMaxPssKb` | {'int': 6072} |
| `chromeRendererPssKb` | {'int': 6072} |
| `chromeRenderers` | {'int': 6072} |
| `chromeTabs` | {'int': 6072} |
| `chromeTabsProbedProfiles` | {'int': 6072} |
| `chromeUtilityPssKb` | {'int': 6072} |
| `desktopPssKb` | {'int': 6072} |
| `hostPssKb` | {'int': 6072} |
| `kind` | {'str': 6072} |
| `memAvailableKb` | {'int': 6072} |
| `memTotalKb` | {'int': 6072} |
| `otherPssKb` | {'int': 6072} |
| `processes` | {'int': 6072} |
| `pssFallbackProcesses` | {'int': 6072} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6072} |
| `boundedLogPssKb` | {'int': 6072} |
| `boxNodeOtherPssKb` | {'int': 6072} |
| `cookiePersistPssKb` | {'int': 6072} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6072} |
| `execDaemonWindowProcesses` | {'int': 6072} |
| `execDaemonWindowPssKb` | {'int': 6072} |
| `kind` | {'str': 6072} |
| `playwrightServerPssKb` | {'int': 6072} |
| `playwrightWorkerPssKb` | {'int': 6072} |
| `sandHostPssKb` | {'int': 6072} |
| `sessionSyncPssKb` | {'int': 6072} |
| `supervisorPssKb` | {'int': 6072} |
| `uaGovernorPssKb` | {'int': 6072} |
| `unrecognizedNodeProcesses` | {'int': 6072} |
| `unrecognizedNodePssKb` | {'int': 6072} |
| `webBotAuthPssKb` | {'int': 6072} |
| `windowRouterPssKb` | {'int': 6072} |
| `xfcePanelPssKb` | {'int': 6072} |
| `xvfbPssKb` | {'int': 6072} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1355} |
| `kind` | {'str': 1355} |
| `source` | {'str': 1355} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6072 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
