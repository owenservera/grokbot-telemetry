# sandbox_telemetry_parse — 2026-12-18 05:33:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5498844 lines=11927
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5362 |
| `process_role_sample` | 5362 |
| `store_fuse_start` | 1193 |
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
| `chromeBrowserPssKb` | {'int': 5362} |
| `chromeGpuPssKb` | {'int': 5362} |
| `chromeOtherPssKb` | {'int': 5362} |
| `chromeProcesses` | {'int': 5362} |
| `chromeProfiles` | {'int': 5362} |
| `chromeRendererMaxPssKb` | {'int': 5362} |
| `chromeRendererPssKb` | {'int': 5362} |
| `chromeRenderers` | {'int': 5362} |
| `chromeTabs` | {'int': 5362} |
| `chromeTabsProbedProfiles` | {'int': 5362} |
| `chromeUtilityPssKb` | {'int': 5362} |
| `desktopPssKb` | {'int': 5362} |
| `hostPssKb` | {'int': 5362} |
| `kind` | {'str': 5362} |
| `memAvailableKb` | {'int': 5362} |
| `memTotalKb` | {'int': 5362} |
| `otherPssKb` | {'int': 5362} |
| `processes` | {'int': 5362} |
| `pssFallbackProcesses` | {'int': 5362} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5362} |
| `boundedLogPssKb` | {'int': 5362} |
| `boxNodeOtherPssKb` | {'int': 5362} |
| `cookiePersistPssKb` | {'int': 5362} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5362} |
| `execDaemonWindowProcesses` | {'int': 5362} |
| `execDaemonWindowPssKb` | {'int': 5362} |
| `kind` | {'str': 5362} |
| `playwrightServerPssKb` | {'int': 5362} |
| `playwrightWorkerPssKb` | {'int': 5362} |
| `sandHostPssKb` | {'int': 5362} |
| `sessionSyncPssKb` | {'int': 5362} |
| `supervisorPssKb` | {'int': 5362} |
| `uaGovernorPssKb` | {'int': 5362} |
| `unrecognizedNodeProcesses` | {'int': 5362} |
| `unrecognizedNodePssKb` | {'int': 5362} |
| `webBotAuthPssKb` | {'int': 5362} |
| `windowRouterPssKb` | {'int': 5362} |
| `xfcePanelPssKb` | {'int': 5362} |
| `xvfbPssKb` | {'int': 5362} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1193} |
| `kind` | {'str': 1193} |
| `source` | {'str': 1193} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5362 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
