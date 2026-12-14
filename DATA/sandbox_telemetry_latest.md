# sandbox_telemetry_parse — 2026-12-14 21:35:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1943406 lines=4285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1897 |
| `process_role_sample` | 1897 |
| `store_fuse_start` | 483 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1897} |
| `chromeGpuPssKb` | {'int': 1897} |
| `chromeOtherPssKb` | {'int': 1897} |
| `chromeProcesses` | {'int': 1897} |
| `chromeProfiles` | {'int': 1897} |
| `chromeRendererMaxPssKb` | {'int': 1897} |
| `chromeRendererPssKb` | {'int': 1897} |
| `chromeRenderers` | {'int': 1897} |
| `chromeTabs` | {'int': 1897} |
| `chromeTabsProbedProfiles` | {'int': 1897} |
| `chromeUtilityPssKb` | {'int': 1897} |
| `desktopPssKb` | {'int': 1897} |
| `hostPssKb` | {'int': 1897} |
| `kind` | {'str': 1897} |
| `memAvailableKb` | {'int': 1897} |
| `memTotalKb` | {'int': 1897} |
| `otherPssKb` | {'int': 1897} |
| `processes` | {'int': 1897} |
| `pssFallbackProcesses` | {'int': 1897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1897} |
| `boundedLogPssKb` | {'int': 1897} |
| `boxNodeOtherPssKb` | {'int': 1897} |
| `cookiePersistPssKb` | {'int': 1897} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1897} |
| `execDaemonWindowProcesses` | {'int': 1897} |
| `execDaemonWindowPssKb` | {'int': 1897} |
| `kind` | {'str': 1897} |
| `playwrightServerPssKb` | {'int': 1897} |
| `playwrightWorkerPssKb` | {'int': 1897} |
| `sandHostPssKb` | {'int': 1897} |
| `sessionSyncPssKb` | {'int': 1897} |
| `supervisorPssKb` | {'int': 1897} |
| `uaGovernorPssKb` | {'int': 1897} |
| `unrecognizedNodeProcesses` | {'int': 1897} |
| `unrecognizedNodePssKb` | {'int': 1897} |
| `webBotAuthPssKb` | {'int': 1897} |
| `windowRouterPssKb` | {'int': 1897} |
| `xfcePanelPssKb` | {'int': 1897} |
| `xvfbPssKb` | {'int': 1897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 483} |
| `kind` | {'str': 483} |
| `source` | {'str': 483} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
