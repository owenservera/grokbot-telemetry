# sandbox_telemetry_parse — 2026-12-19 03:30:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6427342 lines=13944
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6270 |
| `process_role_sample` | 6270 |
| `store_fuse_start` | 1394 |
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
| `chromeBrowserPssKb` | {'int': 6270} |
| `chromeGpuPssKb` | {'int': 6270} |
| `chromeOtherPssKb` | {'int': 6270} |
| `chromeProcesses` | {'int': 6270} |
| `chromeProfiles` | {'int': 6270} |
| `chromeRendererMaxPssKb` | {'int': 6270} |
| `chromeRendererPssKb` | {'int': 6270} |
| `chromeRenderers` | {'int': 6270} |
| `chromeTabs` | {'int': 6270} |
| `chromeTabsProbedProfiles` | {'int': 6270} |
| `chromeUtilityPssKb` | {'int': 6270} |
| `desktopPssKb` | {'int': 6270} |
| `hostPssKb` | {'int': 6270} |
| `kind` | {'str': 6270} |
| `memAvailableKb` | {'int': 6270} |
| `memTotalKb` | {'int': 6270} |
| `otherPssKb` | {'int': 6270} |
| `processes` | {'int': 6270} |
| `pssFallbackProcesses` | {'int': 6270} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6270} |
| `boundedLogPssKb` | {'int': 6270} |
| `boxNodeOtherPssKb` | {'int': 6270} |
| `cookiePersistPssKb` | {'int': 6270} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6270} |
| `execDaemonWindowProcesses` | {'int': 6270} |
| `execDaemonWindowPssKb` | {'int': 6270} |
| `kind` | {'str': 6270} |
| `playwrightServerPssKb` | {'int': 6270} |
| `playwrightWorkerPssKb` | {'int': 6270} |
| `sandHostPssKb` | {'int': 6270} |
| `sessionSyncPssKb` | {'int': 6270} |
| `supervisorPssKb` | {'int': 6270} |
| `uaGovernorPssKb` | {'int': 6270} |
| `unrecognizedNodeProcesses` | {'int': 6270} |
| `unrecognizedNodePssKb` | {'int': 6270} |
| `webBotAuthPssKb` | {'int': 6270} |
| `windowRouterPssKb` | {'int': 6270} |
| `xfcePanelPssKb` | {'int': 6270} |
| `xvfbPssKb` | {'int': 6270} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1394} |
| `kind` | {'str': 1394} |
| `source` | {'str': 1394} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6270 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
