# sandbox_telemetry_parse — 2026-12-15 08:59:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2435113 lines=5347
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2376 |
| `process_role_sample` | 2376 |
| `store_fuse_start` | 587 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2376} |
| `chromeGpuPssKb` | {'int': 2376} |
| `chromeOtherPssKb` | {'int': 2376} |
| `chromeProcesses` | {'int': 2376} |
| `chromeProfiles` | {'int': 2376} |
| `chromeRendererMaxPssKb` | {'int': 2376} |
| `chromeRendererPssKb` | {'int': 2376} |
| `chromeRenderers` | {'int': 2376} |
| `chromeTabs` | {'int': 2376} |
| `chromeTabsProbedProfiles` | {'int': 2376} |
| `chromeUtilityPssKb` | {'int': 2376} |
| `desktopPssKb` | {'int': 2376} |
| `hostPssKb` | {'int': 2376} |
| `kind` | {'str': 2376} |
| `memAvailableKb` | {'int': 2376} |
| `memTotalKb` | {'int': 2376} |
| `otherPssKb` | {'int': 2376} |
| `processes` | {'int': 2376} |
| `pssFallbackProcesses` | {'int': 2376} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2376} |
| `boundedLogPssKb` | {'int': 2376} |
| `boxNodeOtherPssKb` | {'int': 2376} |
| `cookiePersistPssKb` | {'int': 2376} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2376} |
| `execDaemonWindowProcesses` | {'int': 2376} |
| `execDaemonWindowPssKb` | {'int': 2376} |
| `kind` | {'str': 2376} |
| `playwrightServerPssKb` | {'int': 2376} |
| `playwrightWorkerPssKb` | {'int': 2376} |
| `sandHostPssKb` | {'int': 2376} |
| `sessionSyncPssKb` | {'int': 2376} |
| `supervisorPssKb` | {'int': 2376} |
| `uaGovernorPssKb` | {'int': 2376} |
| `unrecognizedNodeProcesses` | {'int': 2376} |
| `unrecognizedNodePssKb` | {'int': 2376} |
| `webBotAuthPssKb` | {'int': 2376} |
| `windowRouterPssKb` | {'int': 2376} |
| `xfcePanelPssKb` | {'int': 2376} |
| `xvfbPssKb` | {'int': 2376} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2376 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
