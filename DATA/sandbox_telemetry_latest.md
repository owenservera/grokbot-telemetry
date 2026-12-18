# sandbox_telemetry_parse — 2026-12-18 11:20:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5752054 lines=12472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5610 |
| `process_role_sample` | 5610 |
| `store_fuse_start` | 1242 |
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
| `chromeBrowserPssKb` | {'int': 5610} |
| `chromeGpuPssKb` | {'int': 5610} |
| `chromeOtherPssKb` | {'int': 5610} |
| `chromeProcesses` | {'int': 5610} |
| `chromeProfiles` | {'int': 5610} |
| `chromeRendererMaxPssKb` | {'int': 5610} |
| `chromeRendererPssKb` | {'int': 5610} |
| `chromeRenderers` | {'int': 5610} |
| `chromeTabs` | {'int': 5610} |
| `chromeTabsProbedProfiles` | {'int': 5610} |
| `chromeUtilityPssKb` | {'int': 5610} |
| `desktopPssKb` | {'int': 5610} |
| `hostPssKb` | {'int': 5610} |
| `kind` | {'str': 5610} |
| `memAvailableKb` | {'int': 5610} |
| `memTotalKb` | {'int': 5610} |
| `otherPssKb` | {'int': 5610} |
| `processes` | {'int': 5610} |
| `pssFallbackProcesses` | {'int': 5610} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5610} |
| `boundedLogPssKb` | {'int': 5610} |
| `boxNodeOtherPssKb` | {'int': 5610} |
| `cookiePersistPssKb` | {'int': 5610} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5610} |
| `execDaemonWindowProcesses` | {'int': 5610} |
| `execDaemonWindowPssKb` | {'int': 5610} |
| `kind` | {'str': 5610} |
| `playwrightServerPssKb` | {'int': 5610} |
| `playwrightWorkerPssKb` | {'int': 5610} |
| `sandHostPssKb` | {'int': 5610} |
| `sessionSyncPssKb` | {'int': 5610} |
| `supervisorPssKb` | {'int': 5610} |
| `uaGovernorPssKb` | {'int': 5610} |
| `unrecognizedNodeProcesses` | {'int': 5610} |
| `unrecognizedNodePssKb` | {'int': 5610} |
| `webBotAuthPssKb` | {'int': 5610} |
| `windowRouterPssKb` | {'int': 5610} |
| `xfcePanelPssKb` | {'int': 5610} |
| `xvfbPssKb` | {'int': 5610} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1242} |
| `kind` | {'str': 1242} |
| `source` | {'str': 1242} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5610 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
