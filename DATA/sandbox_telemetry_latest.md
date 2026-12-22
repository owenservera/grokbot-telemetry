# sandbox_telemetry_parse — 2026-12-22 19:42:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7845646 lines=17020
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7654 |
| `process_role_sample` | 7654 |
| `store_fuse_start` | 1700 |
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
| `chromeBrowserPssKb` | {'int': 7654} |
| `chromeGpuPssKb` | {'int': 7654} |
| `chromeOtherPssKb` | {'int': 7654} |
| `chromeProcesses` | {'int': 7654} |
| `chromeProfiles` | {'int': 7654} |
| `chromeRendererMaxPssKb` | {'int': 7654} |
| `chromeRendererPssKb` | {'int': 7654} |
| `chromeRenderers` | {'int': 7654} |
| `chromeTabs` | {'int': 7654} |
| `chromeTabsProbedProfiles` | {'int': 7654} |
| `chromeUtilityPssKb` | {'int': 7654} |
| `desktopPssKb` | {'int': 7654} |
| `hostPssKb` | {'int': 7654} |
| `kind` | {'str': 7654} |
| `memAvailableKb` | {'int': 7654} |
| `memTotalKb` | {'int': 7654} |
| `otherPssKb` | {'int': 7654} |
| `processes` | {'int': 7654} |
| `pssFallbackProcesses` | {'int': 7654} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7654} |
| `boundedLogPssKb` | {'int': 7654} |
| `boxNodeOtherPssKb` | {'int': 7654} |
| `cookiePersistPssKb` | {'int': 7654} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7654} |
| `execDaemonWindowProcesses` | {'int': 7654} |
| `execDaemonWindowPssKb` | {'int': 7654} |
| `kind` | {'str': 7654} |
| `playwrightServerPssKb` | {'int': 7654} |
| `playwrightWorkerPssKb` | {'int': 7654} |
| `sandHostPssKb` | {'int': 7654} |
| `sessionSyncPssKb` | {'int': 7654} |
| `supervisorPssKb` | {'int': 7654} |
| `uaGovernorPssKb` | {'int': 7654} |
| `unrecognizedNodeProcesses` | {'int': 7654} |
| `unrecognizedNodePssKb` | {'int': 7654} |
| `webBotAuthPssKb` | {'int': 7654} |
| `windowRouterPssKb` | {'int': 7654} |
| `xfcePanelPssKb` | {'int': 7654} |
| `xvfbPssKb` | {'int': 7654} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1700} |
| `kind` | {'str': 1700} |
| `source` | {'str': 1700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7654 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
