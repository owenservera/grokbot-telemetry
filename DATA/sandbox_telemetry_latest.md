# sandbox_telemetry_parse — 2026-12-22 15:17:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7665615 lines=16629
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7479 |
| `process_role_sample` | 7479 |
| `store_fuse_start` | 1659 |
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
| `chromeBrowserPssKb` | {'int': 7479} |
| `chromeGpuPssKb` | {'int': 7479} |
| `chromeOtherPssKb` | {'int': 7479} |
| `chromeProcesses` | {'int': 7479} |
| `chromeProfiles` | {'int': 7479} |
| `chromeRendererMaxPssKb` | {'int': 7479} |
| `chromeRendererPssKb` | {'int': 7479} |
| `chromeRenderers` | {'int': 7479} |
| `chromeTabs` | {'int': 7479} |
| `chromeTabsProbedProfiles` | {'int': 7479} |
| `chromeUtilityPssKb` | {'int': 7479} |
| `desktopPssKb` | {'int': 7479} |
| `hostPssKb` | {'int': 7479} |
| `kind` | {'str': 7479} |
| `memAvailableKb` | {'int': 7479} |
| `memTotalKb` | {'int': 7479} |
| `otherPssKb` | {'int': 7479} |
| `processes` | {'int': 7479} |
| `pssFallbackProcesses` | {'int': 7479} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7479} |
| `boundedLogPssKb` | {'int': 7479} |
| `boxNodeOtherPssKb` | {'int': 7479} |
| `cookiePersistPssKb` | {'int': 7479} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7479} |
| `execDaemonWindowProcesses` | {'int': 7479} |
| `execDaemonWindowPssKb` | {'int': 7479} |
| `kind` | {'str': 7479} |
| `playwrightServerPssKb` | {'int': 7479} |
| `playwrightWorkerPssKb` | {'int': 7479} |
| `sandHostPssKb` | {'int': 7479} |
| `sessionSyncPssKb` | {'int': 7479} |
| `supervisorPssKb` | {'int': 7479} |
| `uaGovernorPssKb` | {'int': 7479} |
| `unrecognizedNodeProcesses` | {'int': 7479} |
| `unrecognizedNodePssKb` | {'int': 7479} |
| `webBotAuthPssKb` | {'int': 7479} |
| `windowRouterPssKb` | {'int': 7479} |
| `xfcePanelPssKb` | {'int': 7479} |
| `xvfbPssKb` | {'int': 7479} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1659} |
| `kind` | {'str': 1659} |
| `source` | {'str': 1659} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7479 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
