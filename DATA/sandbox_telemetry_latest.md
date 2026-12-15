# sandbox_telemetry_parse — 2026-12-15 21:38:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2993857 lines=6554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2920 |
| `process_role_sample` | 2920 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 2920} |
| `chromeGpuPssKb` | {'int': 2920} |
| `chromeOtherPssKb` | {'int': 2920} |
| `chromeProcesses` | {'int': 2920} |
| `chromeProfiles` | {'int': 2920} |
| `chromeRendererMaxPssKb` | {'int': 2920} |
| `chromeRendererPssKb` | {'int': 2920} |
| `chromeRenderers` | {'int': 2920} |
| `chromeTabs` | {'int': 2920} |
| `chromeTabsProbedProfiles` | {'int': 2920} |
| `chromeUtilityPssKb` | {'int': 2920} |
| `desktopPssKb` | {'int': 2920} |
| `hostPssKb` | {'int': 2920} |
| `kind` | {'str': 2920} |
| `memAvailableKb` | {'int': 2920} |
| `memTotalKb` | {'int': 2920} |
| `otherPssKb` | {'int': 2920} |
| `processes` | {'int': 2920} |
| `pssFallbackProcesses` | {'int': 2920} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2920} |
| `boundedLogPssKb` | {'int': 2920} |
| `boxNodeOtherPssKb` | {'int': 2920} |
| `cookiePersistPssKb` | {'int': 2920} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2920} |
| `execDaemonWindowProcesses` | {'int': 2920} |
| `execDaemonWindowPssKb` | {'int': 2920} |
| `kind` | {'str': 2920} |
| `playwrightServerPssKb` | {'int': 2920} |
| `playwrightWorkerPssKb` | {'int': 2920} |
| `sandHostPssKb` | {'int': 2920} |
| `sessionSyncPssKb` | {'int': 2920} |
| `supervisorPssKb` | {'int': 2920} |
| `uaGovernorPssKb` | {'int': 2920} |
| `unrecognizedNodeProcesses` | {'int': 2920} |
| `unrecognizedNodePssKb` | {'int': 2920} |
| `webBotAuthPssKb` | {'int': 2920} |
| `windowRouterPssKb` | {'int': 2920} |
| `xfcePanelPssKb` | {'int': 2920} |
| `xvfbPssKb` | {'int': 2920} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2920 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
