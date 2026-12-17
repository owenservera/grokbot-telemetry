# sandbox_telemetry_parse — 2026-12-17 15:15:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4864794 lines=10566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4743 |
| `process_role_sample` | 4743 |
| `store_fuse_start` | 1070 |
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
| `chromeBrowserPssKb` | {'int': 4743} |
| `chromeGpuPssKb` | {'int': 4743} |
| `chromeOtherPssKb` | {'int': 4743} |
| `chromeProcesses` | {'int': 4743} |
| `chromeProfiles` | {'int': 4743} |
| `chromeRendererMaxPssKb` | {'int': 4743} |
| `chromeRendererPssKb` | {'int': 4743} |
| `chromeRenderers` | {'int': 4743} |
| `chromeTabs` | {'int': 4743} |
| `chromeTabsProbedProfiles` | {'int': 4743} |
| `chromeUtilityPssKb` | {'int': 4743} |
| `desktopPssKb` | {'int': 4743} |
| `hostPssKb` | {'int': 4743} |
| `kind` | {'str': 4743} |
| `memAvailableKb` | {'int': 4743} |
| `memTotalKb` | {'int': 4743} |
| `otherPssKb` | {'int': 4743} |
| `processes` | {'int': 4743} |
| `pssFallbackProcesses` | {'int': 4743} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4743} |
| `boundedLogPssKb` | {'int': 4743} |
| `boxNodeOtherPssKb` | {'int': 4743} |
| `cookiePersistPssKb` | {'int': 4743} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4743} |
| `execDaemonWindowProcesses` | {'int': 4743} |
| `execDaemonWindowPssKb` | {'int': 4743} |
| `kind` | {'str': 4743} |
| `playwrightServerPssKb` | {'int': 4743} |
| `playwrightWorkerPssKb` | {'int': 4743} |
| `sandHostPssKb` | {'int': 4743} |
| `sessionSyncPssKb` | {'int': 4743} |
| `supervisorPssKb` | {'int': 4743} |
| `uaGovernorPssKb` | {'int': 4743} |
| `unrecognizedNodeProcesses` | {'int': 4743} |
| `unrecognizedNodePssKb` | {'int': 4743} |
| `webBotAuthPssKb` | {'int': 4743} |
| `windowRouterPssKb` | {'int': 4743} |
| `xfcePanelPssKb` | {'int': 4743} |
| `xvfbPssKb` | {'int': 4743} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1070} |
| `kind` | {'str': 1070} |
| `source` | {'str': 1070} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4743 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
