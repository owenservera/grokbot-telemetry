# sandbox_telemetry_parse — 2026-12-18 08:52:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5641034 lines=12237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5501 |
| `process_role_sample` | 5501 |
| `store_fuse_start` | 1225 |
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
| `chromeBrowserPssKb` | {'int': 5501} |
| `chromeGpuPssKb` | {'int': 5501} |
| `chromeOtherPssKb` | {'int': 5501} |
| `chromeProcesses` | {'int': 5501} |
| `chromeProfiles` | {'int': 5501} |
| `chromeRendererMaxPssKb` | {'int': 5501} |
| `chromeRendererPssKb` | {'int': 5501} |
| `chromeRenderers` | {'int': 5501} |
| `chromeTabs` | {'int': 5501} |
| `chromeTabsProbedProfiles` | {'int': 5501} |
| `chromeUtilityPssKb` | {'int': 5501} |
| `desktopPssKb` | {'int': 5501} |
| `hostPssKb` | {'int': 5501} |
| `kind` | {'str': 5501} |
| `memAvailableKb` | {'int': 5501} |
| `memTotalKb` | {'int': 5501} |
| `otherPssKb` | {'int': 5501} |
| `processes` | {'int': 5501} |
| `pssFallbackProcesses` | {'int': 5501} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5501} |
| `boundedLogPssKb` | {'int': 5501} |
| `boxNodeOtherPssKb` | {'int': 5501} |
| `cookiePersistPssKb` | {'int': 5501} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5501} |
| `execDaemonWindowProcesses` | {'int': 5501} |
| `execDaemonWindowPssKb` | {'int': 5501} |
| `kind` | {'str': 5501} |
| `playwrightServerPssKb` | {'int': 5501} |
| `playwrightWorkerPssKb` | {'int': 5501} |
| `sandHostPssKb` | {'int': 5501} |
| `sessionSyncPssKb` | {'int': 5501} |
| `supervisorPssKb` | {'int': 5501} |
| `uaGovernorPssKb` | {'int': 5501} |
| `unrecognizedNodeProcesses` | {'int': 5501} |
| `unrecognizedNodePssKb` | {'int': 5501} |
| `webBotAuthPssKb` | {'int': 5501} |
| `windowRouterPssKb` | {'int': 5501} |
| `xfcePanelPssKb` | {'int': 5501} |
| `xvfbPssKb` | {'int': 5501} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1225} |
| `kind` | {'str': 1225} |
| `source` | {'str': 1225} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5501 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
