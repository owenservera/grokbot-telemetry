# sandbox_telemetry_parse — 2026-12-19 03:42:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6438555 lines=13968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6281 |
| `process_role_sample` | 6281 |
| `store_fuse_start` | 1396 |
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
| `chromeBrowserPssKb` | {'int': 6281} |
| `chromeGpuPssKb` | {'int': 6281} |
| `chromeOtherPssKb` | {'int': 6281} |
| `chromeProcesses` | {'int': 6281} |
| `chromeProfiles` | {'int': 6281} |
| `chromeRendererMaxPssKb` | {'int': 6281} |
| `chromeRendererPssKb` | {'int': 6281} |
| `chromeRenderers` | {'int': 6281} |
| `chromeTabs` | {'int': 6281} |
| `chromeTabsProbedProfiles` | {'int': 6281} |
| `chromeUtilityPssKb` | {'int': 6281} |
| `desktopPssKb` | {'int': 6281} |
| `hostPssKb` | {'int': 6281} |
| `kind` | {'str': 6281} |
| `memAvailableKb` | {'int': 6281} |
| `memTotalKb` | {'int': 6281} |
| `otherPssKb` | {'int': 6281} |
| `processes` | {'int': 6281} |
| `pssFallbackProcesses` | {'int': 6281} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6281} |
| `boundedLogPssKb` | {'int': 6281} |
| `boxNodeOtherPssKb` | {'int': 6281} |
| `cookiePersistPssKb` | {'int': 6281} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6281} |
| `execDaemonWindowProcesses` | {'int': 6281} |
| `execDaemonWindowPssKb` | {'int': 6281} |
| `kind` | {'str': 6281} |
| `playwrightServerPssKb` | {'int': 6281} |
| `playwrightWorkerPssKb` | {'int': 6281} |
| `sandHostPssKb` | {'int': 6281} |
| `sessionSyncPssKb` | {'int': 6281} |
| `supervisorPssKb` | {'int': 6281} |
| `uaGovernorPssKb` | {'int': 6281} |
| `unrecognizedNodeProcesses` | {'int': 6281} |
| `unrecognizedNodePssKb` | {'int': 6281} |
| `webBotAuthPssKb` | {'int': 6281} |
| `windowRouterPssKb` | {'int': 6281} |
| `xfcePanelPssKb` | {'int': 6281} |
| `xvfbPssKb` | {'int': 6281} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1396} |
| `kind` | {'str': 1396} |
| `source` | {'str': 1396} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6281 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
