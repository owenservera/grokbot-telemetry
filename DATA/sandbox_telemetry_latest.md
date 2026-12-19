# sandbox_telemetry_parse — 2026-12-19 05:10:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6491898 lines=14086
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6333 |
| `process_role_sample` | 6333 |
| `store_fuse_start` | 1410 |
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
| `chromeBrowserPssKb` | {'int': 6333} |
| `chromeGpuPssKb` | {'int': 6333} |
| `chromeOtherPssKb` | {'int': 6333} |
| `chromeProcesses` | {'int': 6333} |
| `chromeProfiles` | {'int': 6333} |
| `chromeRendererMaxPssKb` | {'int': 6333} |
| `chromeRendererPssKb` | {'int': 6333} |
| `chromeRenderers` | {'int': 6333} |
| `chromeTabs` | {'int': 6333} |
| `chromeTabsProbedProfiles` | {'int': 6333} |
| `chromeUtilityPssKb` | {'int': 6333} |
| `desktopPssKb` | {'int': 6333} |
| `hostPssKb` | {'int': 6333} |
| `kind` | {'str': 6333} |
| `memAvailableKb` | {'int': 6333} |
| `memTotalKb` | {'int': 6333} |
| `otherPssKb` | {'int': 6333} |
| `processes` | {'int': 6333} |
| `pssFallbackProcesses` | {'int': 6333} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6333} |
| `boundedLogPssKb` | {'int': 6333} |
| `boxNodeOtherPssKb` | {'int': 6333} |
| `cookiePersistPssKb` | {'int': 6333} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6333} |
| `execDaemonWindowProcesses` | {'int': 6333} |
| `execDaemonWindowPssKb` | {'int': 6333} |
| `kind` | {'str': 6333} |
| `playwrightServerPssKb` | {'int': 6333} |
| `playwrightWorkerPssKb` | {'int': 6333} |
| `sandHostPssKb` | {'int': 6333} |
| `sessionSyncPssKb` | {'int': 6333} |
| `supervisorPssKb` | {'int': 6333} |
| `uaGovernorPssKb` | {'int': 6333} |
| `unrecognizedNodeProcesses` | {'int': 6333} |
| `unrecognizedNodePssKb` | {'int': 6333} |
| `webBotAuthPssKb` | {'int': 6333} |
| `windowRouterPssKb` | {'int': 6333} |
| `xfcePanelPssKb` | {'int': 6333} |
| `xvfbPssKb` | {'int': 6333} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1410} |
| `kind` | {'str': 1410} |
| `source` | {'str': 1410} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6333 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
