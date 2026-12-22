# sandbox_telemetry_parse — 2026-12-22 23:58:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8010826 lines=17385
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7814 |
| `process_role_sample` | 7814 |
| `store_fuse_start` | 1745 |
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
| `chromeBrowserPssKb` | {'int': 7814} |
| `chromeGpuPssKb` | {'int': 7814} |
| `chromeOtherPssKb` | {'int': 7814} |
| `chromeProcesses` | {'int': 7814} |
| `chromeProfiles` | {'int': 7814} |
| `chromeRendererMaxPssKb` | {'int': 7814} |
| `chromeRendererPssKb` | {'int': 7814} |
| `chromeRenderers` | {'int': 7814} |
| `chromeTabs` | {'int': 7814} |
| `chromeTabsProbedProfiles` | {'int': 7814} |
| `chromeUtilityPssKb` | {'int': 7814} |
| `desktopPssKb` | {'int': 7814} |
| `hostPssKb` | {'int': 7814} |
| `kind` | {'str': 7814} |
| `memAvailableKb` | {'int': 7814} |
| `memTotalKb` | {'int': 7814} |
| `otherPssKb` | {'int': 7814} |
| `processes` | {'int': 7814} |
| `pssFallbackProcesses` | {'int': 7814} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7814} |
| `boundedLogPssKb` | {'int': 7814} |
| `boxNodeOtherPssKb` | {'int': 7814} |
| `cookiePersistPssKb` | {'int': 7814} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7814} |
| `execDaemonWindowProcesses` | {'int': 7814} |
| `execDaemonWindowPssKb` | {'int': 7814} |
| `kind` | {'str': 7814} |
| `playwrightServerPssKb` | {'int': 7814} |
| `playwrightWorkerPssKb` | {'int': 7814} |
| `sandHostPssKb` | {'int': 7814} |
| `sessionSyncPssKb` | {'int': 7814} |
| `supervisorPssKb` | {'int': 7814} |
| `uaGovernorPssKb` | {'int': 7814} |
| `unrecognizedNodeProcesses` | {'int': 7814} |
| `unrecognizedNodePssKb` | {'int': 7814} |
| `webBotAuthPssKb` | {'int': 7814} |
| `windowRouterPssKb` | {'int': 7814} |
| `xfcePanelPssKb` | {'int': 7814} |
| `xvfbPssKb` | {'int': 7814} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1745} |
| `kind` | {'str': 1745} |
| `source` | {'str': 1745} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7814 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
