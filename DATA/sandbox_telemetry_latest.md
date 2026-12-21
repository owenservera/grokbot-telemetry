# sandbox_telemetry_parse — 2026-12-21 19:39:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6849813 lines=14857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6683 |
| `process_role_sample` | 6683 |
| `store_fuse_start` | 1479 |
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
| `chromeBrowserPssKb` | {'int': 6683} |
| `chromeGpuPssKb` | {'int': 6683} |
| `chromeOtherPssKb` | {'int': 6683} |
| `chromeProcesses` | {'int': 6683} |
| `chromeProfiles` | {'int': 6683} |
| `chromeRendererMaxPssKb` | {'int': 6683} |
| `chromeRendererPssKb` | {'int': 6683} |
| `chromeRenderers` | {'int': 6683} |
| `chromeTabs` | {'int': 6683} |
| `chromeTabsProbedProfiles` | {'int': 6683} |
| `chromeUtilityPssKb` | {'int': 6683} |
| `desktopPssKb` | {'int': 6683} |
| `hostPssKb` | {'int': 6683} |
| `kind` | {'str': 6683} |
| `memAvailableKb` | {'int': 6683} |
| `memTotalKb` | {'int': 6683} |
| `otherPssKb` | {'int': 6683} |
| `processes` | {'int': 6683} |
| `pssFallbackProcesses` | {'int': 6683} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6683} |
| `boundedLogPssKb` | {'int': 6683} |
| `boxNodeOtherPssKb` | {'int': 6683} |
| `cookiePersistPssKb` | {'int': 6683} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6683} |
| `execDaemonWindowProcesses` | {'int': 6683} |
| `execDaemonWindowPssKb` | {'int': 6683} |
| `kind` | {'str': 6683} |
| `playwrightServerPssKb` | {'int': 6683} |
| `playwrightWorkerPssKb` | {'int': 6683} |
| `sandHostPssKb` | {'int': 6683} |
| `sessionSyncPssKb` | {'int': 6683} |
| `supervisorPssKb` | {'int': 6683} |
| `uaGovernorPssKb` | {'int': 6683} |
| `unrecognizedNodeProcesses` | {'int': 6683} |
| `unrecognizedNodePssKb` | {'int': 6683} |
| `webBotAuthPssKb` | {'int': 6683} |
| `windowRouterPssKb` | {'int': 6683} |
| `xfcePanelPssKb` | {'int': 6683} |
| `xvfbPssKb` | {'int': 6683} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1479} |
| `kind` | {'str': 1479} |
| `source` | {'str': 1479} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6683 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
