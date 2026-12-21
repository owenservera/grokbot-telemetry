# sandbox_telemetry_parse — 2026-12-21 21:55:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6951597 lines=15073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6783 |
| `process_role_sample` | 6783 |
| `store_fuse_start` | 1495 |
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
| `chromeBrowserPssKb` | {'int': 6783} |
| `chromeGpuPssKb` | {'int': 6783} |
| `chromeOtherPssKb` | {'int': 6783} |
| `chromeProcesses` | {'int': 6783} |
| `chromeProfiles` | {'int': 6783} |
| `chromeRendererMaxPssKb` | {'int': 6783} |
| `chromeRendererPssKb` | {'int': 6783} |
| `chromeRenderers` | {'int': 6783} |
| `chromeTabs` | {'int': 6783} |
| `chromeTabsProbedProfiles` | {'int': 6783} |
| `chromeUtilityPssKb` | {'int': 6783} |
| `desktopPssKb` | {'int': 6783} |
| `hostPssKb` | {'int': 6783} |
| `kind` | {'str': 6783} |
| `memAvailableKb` | {'int': 6783} |
| `memTotalKb` | {'int': 6783} |
| `otherPssKb` | {'int': 6783} |
| `processes` | {'int': 6783} |
| `pssFallbackProcesses` | {'int': 6783} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6783} |
| `boundedLogPssKb` | {'int': 6783} |
| `boxNodeOtherPssKb` | {'int': 6783} |
| `cookiePersistPssKb` | {'int': 6783} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6783} |
| `execDaemonWindowProcesses` | {'int': 6783} |
| `execDaemonWindowPssKb` | {'int': 6783} |
| `kind` | {'str': 6783} |
| `playwrightServerPssKb` | {'int': 6783} |
| `playwrightWorkerPssKb` | {'int': 6783} |
| `sandHostPssKb` | {'int': 6783} |
| `sessionSyncPssKb` | {'int': 6783} |
| `supervisorPssKb` | {'int': 6783} |
| `uaGovernorPssKb` | {'int': 6783} |
| `unrecognizedNodeProcesses` | {'int': 6783} |
| `unrecognizedNodePssKb` | {'int': 6783} |
| `webBotAuthPssKb` | {'int': 6783} |
| `windowRouterPssKb` | {'int': 6783} |
| `xfcePanelPssKb` | {'int': 6783} |
| `xvfbPssKb` | {'int': 6783} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1495} |
| `kind` | {'str': 1495} |
| `source` | {'str': 1495} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6783 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
