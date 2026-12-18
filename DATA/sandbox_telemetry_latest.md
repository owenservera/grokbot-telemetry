# sandbox_telemetry_parse — 2026-12-18 22:26:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6203798 lines=13462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6051 |
| `process_role_sample` | 6051 |
| `store_fuse_start` | 1350 |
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
| `chromeBrowserPssKb` | {'int': 6051} |
| `chromeGpuPssKb` | {'int': 6051} |
| `chromeOtherPssKb` | {'int': 6051} |
| `chromeProcesses` | {'int': 6051} |
| `chromeProfiles` | {'int': 6051} |
| `chromeRendererMaxPssKb` | {'int': 6051} |
| `chromeRendererPssKb` | {'int': 6051} |
| `chromeRenderers` | {'int': 6051} |
| `chromeTabs` | {'int': 6051} |
| `chromeTabsProbedProfiles` | {'int': 6051} |
| `chromeUtilityPssKb` | {'int': 6051} |
| `desktopPssKb` | {'int': 6051} |
| `hostPssKb` | {'int': 6051} |
| `kind` | {'str': 6051} |
| `memAvailableKb` | {'int': 6051} |
| `memTotalKb` | {'int': 6051} |
| `otherPssKb` | {'int': 6051} |
| `processes` | {'int': 6051} |
| `pssFallbackProcesses` | {'int': 6051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6051} |
| `boundedLogPssKb` | {'int': 6051} |
| `boxNodeOtherPssKb` | {'int': 6051} |
| `cookiePersistPssKb` | {'int': 6051} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6051} |
| `execDaemonWindowProcesses` | {'int': 6051} |
| `execDaemonWindowPssKb` | {'int': 6051} |
| `kind` | {'str': 6051} |
| `playwrightServerPssKb` | {'int': 6051} |
| `playwrightWorkerPssKb` | {'int': 6051} |
| `sandHostPssKb` | {'int': 6051} |
| `sessionSyncPssKb` | {'int': 6051} |
| `supervisorPssKb` | {'int': 6051} |
| `uaGovernorPssKb` | {'int': 6051} |
| `unrecognizedNodeProcesses` | {'int': 6051} |
| `unrecognizedNodePssKb` | {'int': 6051} |
| `webBotAuthPssKb` | {'int': 6051} |
| `windowRouterPssKb` | {'int': 6051} |
| `xfcePanelPssKb` | {'int': 6051} |
| `xvfbPssKb` | {'int': 6051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1350} |
| `kind` | {'str': 1350} |
| `source` | {'str': 1350} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
