# sandbox_telemetry_parse — 2026-12-16 10:27:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3537841 lines=7732
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3449 |
| `process_role_sample` | 3449 |
| `store_fuse_start` | 824 |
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
| `chromeBrowserPssKb` | {'int': 3449} |
| `chromeGpuPssKb` | {'int': 3449} |
| `chromeOtherPssKb` | {'int': 3449} |
| `chromeProcesses` | {'int': 3449} |
| `chromeProfiles` | {'int': 3449} |
| `chromeRendererMaxPssKb` | {'int': 3449} |
| `chromeRendererPssKb` | {'int': 3449} |
| `chromeRenderers` | {'int': 3449} |
| `chromeTabs` | {'int': 3449} |
| `chromeTabsProbedProfiles` | {'int': 3449} |
| `chromeUtilityPssKb` | {'int': 3449} |
| `desktopPssKb` | {'int': 3449} |
| `hostPssKb` | {'int': 3449} |
| `kind` | {'str': 3449} |
| `memAvailableKb` | {'int': 3449} |
| `memTotalKb` | {'int': 3449} |
| `otherPssKb` | {'int': 3449} |
| `processes` | {'int': 3449} |
| `pssFallbackProcesses` | {'int': 3449} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3449} |
| `boundedLogPssKb` | {'int': 3449} |
| `boxNodeOtherPssKb` | {'int': 3449} |
| `cookiePersistPssKb` | {'int': 3449} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3449} |
| `execDaemonWindowProcesses` | {'int': 3449} |
| `execDaemonWindowPssKb` | {'int': 3449} |
| `kind` | {'str': 3449} |
| `playwrightServerPssKb` | {'int': 3449} |
| `playwrightWorkerPssKb` | {'int': 3449} |
| `sandHostPssKb` | {'int': 3449} |
| `sessionSyncPssKb` | {'int': 3449} |
| `supervisorPssKb` | {'int': 3449} |
| `uaGovernorPssKb` | {'int': 3449} |
| `unrecognizedNodeProcesses` | {'int': 3449} |
| `unrecognizedNodePssKb` | {'int': 3449} |
| `webBotAuthPssKb` | {'int': 3449} |
| `windowRouterPssKb` | {'int': 3449} |
| `xfcePanelPssKb` | {'int': 3449} |
| `xvfbPssKb` | {'int': 3449} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 824} |
| `kind` | {'str': 824} |
| `source` | {'str': 824} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3449 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
