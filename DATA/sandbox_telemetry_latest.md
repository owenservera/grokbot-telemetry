# sandbox_telemetry_parse — 2026-12-16 08:05:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3435512 lines=7516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3349 |
| `process_role_sample` | 3349 |
| `store_fuse_start` | 808 |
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
| `chromeBrowserPssKb` | {'int': 3349} |
| `chromeGpuPssKb` | {'int': 3349} |
| `chromeOtherPssKb` | {'int': 3349} |
| `chromeProcesses` | {'int': 3349} |
| `chromeProfiles` | {'int': 3349} |
| `chromeRendererMaxPssKb` | {'int': 3349} |
| `chromeRendererPssKb` | {'int': 3349} |
| `chromeRenderers` | {'int': 3349} |
| `chromeTabs` | {'int': 3349} |
| `chromeTabsProbedProfiles` | {'int': 3349} |
| `chromeUtilityPssKb` | {'int': 3349} |
| `desktopPssKb` | {'int': 3349} |
| `hostPssKb` | {'int': 3349} |
| `kind` | {'str': 3349} |
| `memAvailableKb` | {'int': 3349} |
| `memTotalKb` | {'int': 3349} |
| `otherPssKb` | {'int': 3349} |
| `processes` | {'int': 3349} |
| `pssFallbackProcesses` | {'int': 3349} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3349} |
| `boundedLogPssKb` | {'int': 3349} |
| `boxNodeOtherPssKb` | {'int': 3349} |
| `cookiePersistPssKb` | {'int': 3349} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3349} |
| `execDaemonWindowProcesses` | {'int': 3349} |
| `execDaemonWindowPssKb` | {'int': 3349} |
| `kind` | {'str': 3349} |
| `playwrightServerPssKb` | {'int': 3349} |
| `playwrightWorkerPssKb` | {'int': 3349} |
| `sandHostPssKb` | {'int': 3349} |
| `sessionSyncPssKb` | {'int': 3349} |
| `supervisorPssKb` | {'int': 3349} |
| `uaGovernorPssKb` | {'int': 3349} |
| `unrecognizedNodeProcesses` | {'int': 3349} |
| `unrecognizedNodePssKb` | {'int': 3349} |
| `webBotAuthPssKb` | {'int': 3349} |
| `windowRouterPssKb` | {'int': 3349} |
| `xfcePanelPssKb` | {'int': 3349} |
| `xvfbPssKb` | {'int': 3349} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 808} |
| `kind` | {'str': 808} |
| `source` | {'str': 808} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3349 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
