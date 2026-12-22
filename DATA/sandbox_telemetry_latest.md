# sandbox_telemetry_parse — 2026-12-22 22:36:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7959144 lines=17270
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7764 |
| `process_role_sample` | 7764 |
| `store_fuse_start` | 1730 |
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
| `chromeBrowserPssKb` | {'int': 7764} |
| `chromeGpuPssKb` | {'int': 7764} |
| `chromeOtherPssKb` | {'int': 7764} |
| `chromeProcesses` | {'int': 7764} |
| `chromeProfiles` | {'int': 7764} |
| `chromeRendererMaxPssKb` | {'int': 7764} |
| `chromeRendererPssKb` | {'int': 7764} |
| `chromeRenderers` | {'int': 7764} |
| `chromeTabs` | {'int': 7764} |
| `chromeTabsProbedProfiles` | {'int': 7764} |
| `chromeUtilityPssKb` | {'int': 7764} |
| `desktopPssKb` | {'int': 7764} |
| `hostPssKb` | {'int': 7764} |
| `kind` | {'str': 7764} |
| `memAvailableKb` | {'int': 7764} |
| `memTotalKb` | {'int': 7764} |
| `otherPssKb` | {'int': 7764} |
| `processes` | {'int': 7764} |
| `pssFallbackProcesses` | {'int': 7764} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7764} |
| `boundedLogPssKb` | {'int': 7764} |
| `boxNodeOtherPssKb` | {'int': 7764} |
| `cookiePersistPssKb` | {'int': 7764} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7764} |
| `execDaemonWindowProcesses` | {'int': 7764} |
| `execDaemonWindowPssKb` | {'int': 7764} |
| `kind` | {'str': 7764} |
| `playwrightServerPssKb` | {'int': 7764} |
| `playwrightWorkerPssKb` | {'int': 7764} |
| `sandHostPssKb` | {'int': 7764} |
| `sessionSyncPssKb` | {'int': 7764} |
| `supervisorPssKb` | {'int': 7764} |
| `uaGovernorPssKb` | {'int': 7764} |
| `unrecognizedNodeProcesses` | {'int': 7764} |
| `unrecognizedNodePssKb` | {'int': 7764} |
| `webBotAuthPssKb` | {'int': 7764} |
| `windowRouterPssKb` | {'int': 7764} |
| `xfcePanelPssKb` | {'int': 7764} |
| `xvfbPssKb` | {'int': 7764} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1730} |
| `kind` | {'str': 1730} |
| `source` | {'str': 1730} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7764 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
