# sandbox_telemetry_parse — 2026-12-22 12:04:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7534022 lines=16344
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7351 |
| `process_role_sample` | 7351 |
| `store_fuse_start` | 1630 |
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
| `chromeBrowserPssKb` | {'int': 7351} |
| `chromeGpuPssKb` | {'int': 7351} |
| `chromeOtherPssKb` | {'int': 7351} |
| `chromeProcesses` | {'int': 7351} |
| `chromeProfiles` | {'int': 7351} |
| `chromeRendererMaxPssKb` | {'int': 7351} |
| `chromeRendererPssKb` | {'int': 7351} |
| `chromeRenderers` | {'int': 7351} |
| `chromeTabs` | {'int': 7351} |
| `chromeTabsProbedProfiles` | {'int': 7351} |
| `chromeUtilityPssKb` | {'int': 7351} |
| `desktopPssKb` | {'int': 7351} |
| `hostPssKb` | {'int': 7351} |
| `kind` | {'str': 7351} |
| `memAvailableKb` | {'int': 7351} |
| `memTotalKb` | {'int': 7351} |
| `otherPssKb` | {'int': 7351} |
| `processes` | {'int': 7351} |
| `pssFallbackProcesses` | {'int': 7351} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7351} |
| `boundedLogPssKb` | {'int': 7351} |
| `boxNodeOtherPssKb` | {'int': 7351} |
| `cookiePersistPssKb` | {'int': 7351} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7351} |
| `execDaemonWindowProcesses` | {'int': 7351} |
| `execDaemonWindowPssKb` | {'int': 7351} |
| `kind` | {'str': 7351} |
| `playwrightServerPssKb` | {'int': 7351} |
| `playwrightWorkerPssKb` | {'int': 7351} |
| `sandHostPssKb` | {'int': 7351} |
| `sessionSyncPssKb` | {'int': 7351} |
| `supervisorPssKb` | {'int': 7351} |
| `uaGovernorPssKb` | {'int': 7351} |
| `unrecognizedNodeProcesses` | {'int': 7351} |
| `unrecognizedNodePssKb` | {'int': 7351} |
| `webBotAuthPssKb` | {'int': 7351} |
| `windowRouterPssKb` | {'int': 7351} |
| `xfcePanelPssKb` | {'int': 7351} |
| `xvfbPssKb` | {'int': 7351} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1630} |
| `kind` | {'str': 1630} |
| `source` | {'str': 1630} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7351 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
