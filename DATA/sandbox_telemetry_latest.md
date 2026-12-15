# sandbox_telemetry_parse — 2026-12-15 20:08:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2916471 lines=6395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2844 |
| `process_role_sample` | 2844 |
| `store_fuse_start` | 697 |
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
| `chromeBrowserPssKb` | {'int': 2844} |
| `chromeGpuPssKb` | {'int': 2844} |
| `chromeOtherPssKb` | {'int': 2844} |
| `chromeProcesses` | {'int': 2844} |
| `chromeProfiles` | {'int': 2844} |
| `chromeRendererMaxPssKb` | {'int': 2844} |
| `chromeRendererPssKb` | {'int': 2844} |
| `chromeRenderers` | {'int': 2844} |
| `chromeTabs` | {'int': 2844} |
| `chromeTabsProbedProfiles` | {'int': 2844} |
| `chromeUtilityPssKb` | {'int': 2844} |
| `desktopPssKb` | {'int': 2844} |
| `hostPssKb` | {'int': 2844} |
| `kind` | {'str': 2844} |
| `memAvailableKb` | {'int': 2844} |
| `memTotalKb` | {'int': 2844} |
| `otherPssKb` | {'int': 2844} |
| `processes` | {'int': 2844} |
| `pssFallbackProcesses` | {'int': 2844} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2844} |
| `boundedLogPssKb` | {'int': 2844} |
| `boxNodeOtherPssKb` | {'int': 2844} |
| `cookiePersistPssKb` | {'int': 2844} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2844} |
| `execDaemonWindowProcesses` | {'int': 2844} |
| `execDaemonWindowPssKb` | {'int': 2844} |
| `kind` | {'str': 2844} |
| `playwrightServerPssKb` | {'int': 2844} |
| `playwrightWorkerPssKb` | {'int': 2844} |
| `sandHostPssKb` | {'int': 2844} |
| `sessionSyncPssKb` | {'int': 2844} |
| `supervisorPssKb` | {'int': 2844} |
| `uaGovernorPssKb` | {'int': 2844} |
| `unrecognizedNodeProcesses` | {'int': 2844} |
| `unrecognizedNodePssKb` | {'int': 2844} |
| `webBotAuthPssKb` | {'int': 2844} |
| `windowRouterPssKb` | {'int': 2844} |
| `xfcePanelPssKb` | {'int': 2844} |
| `xvfbPssKb` | {'int': 2844} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 697} |
| `kind` | {'str': 697} |
| `source` | {'str': 697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2844 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
