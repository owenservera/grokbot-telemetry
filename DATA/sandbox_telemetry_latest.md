# sandbox_telemetry_parse — 2026-12-22 00:05:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7049644 lines=15285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6879 |
| `process_role_sample` | 6879 |
| `store_fuse_start` | 1515 |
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
| `chromeBrowserPssKb` | {'int': 6879} |
| `chromeGpuPssKb` | {'int': 6879} |
| `chromeOtherPssKb` | {'int': 6879} |
| `chromeProcesses` | {'int': 6879} |
| `chromeProfiles` | {'int': 6879} |
| `chromeRendererMaxPssKb` | {'int': 6879} |
| `chromeRendererPssKb` | {'int': 6879} |
| `chromeRenderers` | {'int': 6879} |
| `chromeTabs` | {'int': 6879} |
| `chromeTabsProbedProfiles` | {'int': 6879} |
| `chromeUtilityPssKb` | {'int': 6879} |
| `desktopPssKb` | {'int': 6879} |
| `hostPssKb` | {'int': 6879} |
| `kind` | {'str': 6879} |
| `memAvailableKb` | {'int': 6879} |
| `memTotalKb` | {'int': 6879} |
| `otherPssKb` | {'int': 6879} |
| `processes` | {'int': 6879} |
| `pssFallbackProcesses` | {'int': 6879} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6879} |
| `boundedLogPssKb` | {'int': 6879} |
| `boxNodeOtherPssKb` | {'int': 6879} |
| `cookiePersistPssKb` | {'int': 6879} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6879} |
| `execDaemonWindowProcesses` | {'int': 6879} |
| `execDaemonWindowPssKb` | {'int': 6879} |
| `kind` | {'str': 6879} |
| `playwrightServerPssKb` | {'int': 6879} |
| `playwrightWorkerPssKb` | {'int': 6879} |
| `sandHostPssKb` | {'int': 6879} |
| `sessionSyncPssKb` | {'int': 6879} |
| `supervisorPssKb` | {'int': 6879} |
| `uaGovernorPssKb` | {'int': 6879} |
| `unrecognizedNodeProcesses` | {'int': 6879} |
| `unrecognizedNodePssKb` | {'int': 6879} |
| `webBotAuthPssKb` | {'int': 6879} |
| `windowRouterPssKb` | {'int': 6879} |
| `xfcePanelPssKb` | {'int': 6879} |
| `xvfbPssKb` | {'int': 6879} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1515} |
| `kind` | {'str': 1515} |
| `source` | {'str': 1515} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6879 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
