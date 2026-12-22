# sandbox_telemetry_parse — 2026-12-22 21:29:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7921850 lines=17186
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7728 |
| `process_role_sample` | 7728 |
| `store_fuse_start` | 1718 |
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
| `chromeBrowserPssKb` | {'int': 7728} |
| `chromeGpuPssKb` | {'int': 7728} |
| `chromeOtherPssKb` | {'int': 7728} |
| `chromeProcesses` | {'int': 7728} |
| `chromeProfiles` | {'int': 7728} |
| `chromeRendererMaxPssKb` | {'int': 7728} |
| `chromeRendererPssKb` | {'int': 7728} |
| `chromeRenderers` | {'int': 7728} |
| `chromeTabs` | {'int': 7728} |
| `chromeTabsProbedProfiles` | {'int': 7728} |
| `chromeUtilityPssKb` | {'int': 7728} |
| `desktopPssKb` | {'int': 7728} |
| `hostPssKb` | {'int': 7728} |
| `kind` | {'str': 7728} |
| `memAvailableKb` | {'int': 7728} |
| `memTotalKb` | {'int': 7728} |
| `otherPssKb` | {'int': 7728} |
| `processes` | {'int': 7728} |
| `pssFallbackProcesses` | {'int': 7728} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7728} |
| `boundedLogPssKb` | {'int': 7728} |
| `boxNodeOtherPssKb` | {'int': 7728} |
| `cookiePersistPssKb` | {'int': 7728} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7728} |
| `execDaemonWindowProcesses` | {'int': 7728} |
| `execDaemonWindowPssKb` | {'int': 7728} |
| `kind` | {'str': 7728} |
| `playwrightServerPssKb` | {'int': 7728} |
| `playwrightWorkerPssKb` | {'int': 7728} |
| `sandHostPssKb` | {'int': 7728} |
| `sessionSyncPssKb` | {'int': 7728} |
| `supervisorPssKb` | {'int': 7728} |
| `uaGovernorPssKb` | {'int': 7728} |
| `unrecognizedNodeProcesses` | {'int': 7728} |
| `unrecognizedNodePssKb` | {'int': 7728} |
| `webBotAuthPssKb` | {'int': 7728} |
| `windowRouterPssKb` | {'int': 7728} |
| `xfcePanelPssKb` | {'int': 7728} |
| `xvfbPssKb` | {'int': 7728} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1718} |
| `kind` | {'str': 1718} |
| `source` | {'str': 1718} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7728 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
