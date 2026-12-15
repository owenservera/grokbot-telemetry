# sandbox_telemetry_parse — 2026-12-15 11:36:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2548262 lines=5594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2486 |
| `process_role_sample` | 2486 |
| `store_fuse_start` | 614 |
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
| `chromeBrowserPssKb` | {'int': 2486} |
| `chromeGpuPssKb` | {'int': 2486} |
| `chromeOtherPssKb` | {'int': 2486} |
| `chromeProcesses` | {'int': 2486} |
| `chromeProfiles` | {'int': 2486} |
| `chromeRendererMaxPssKb` | {'int': 2486} |
| `chromeRendererPssKb` | {'int': 2486} |
| `chromeRenderers` | {'int': 2486} |
| `chromeTabs` | {'int': 2486} |
| `chromeTabsProbedProfiles` | {'int': 2486} |
| `chromeUtilityPssKb` | {'int': 2486} |
| `desktopPssKb` | {'int': 2486} |
| `hostPssKb` | {'int': 2486} |
| `kind` | {'str': 2486} |
| `memAvailableKb` | {'int': 2486} |
| `memTotalKb` | {'int': 2486} |
| `otherPssKb` | {'int': 2486} |
| `processes` | {'int': 2486} |
| `pssFallbackProcesses` | {'int': 2486} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2486} |
| `boundedLogPssKb` | {'int': 2486} |
| `boxNodeOtherPssKb` | {'int': 2486} |
| `cookiePersistPssKb` | {'int': 2486} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2486} |
| `execDaemonWindowProcesses` | {'int': 2486} |
| `execDaemonWindowPssKb` | {'int': 2486} |
| `kind` | {'str': 2486} |
| `playwrightServerPssKb` | {'int': 2486} |
| `playwrightWorkerPssKb` | {'int': 2486} |
| `sandHostPssKb` | {'int': 2486} |
| `sessionSyncPssKb` | {'int': 2486} |
| `supervisorPssKb` | {'int': 2486} |
| `uaGovernorPssKb` | {'int': 2486} |
| `unrecognizedNodeProcesses` | {'int': 2486} |
| `unrecognizedNodePssKb` | {'int': 2486} |
| `webBotAuthPssKb` | {'int': 2486} |
| `windowRouterPssKb` | {'int': 2486} |
| `xfcePanelPssKb` | {'int': 2486} |
| `xvfbPssKb` | {'int': 2486} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 614} |
| `kind` | {'str': 614} |
| `source` | {'str': 614} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2486 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
