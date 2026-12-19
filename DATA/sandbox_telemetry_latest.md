# sandbox_telemetry_parse — 2026-12-19 02:35:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6388528 lines=13860
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6232 |
| `process_role_sample` | 6232 |
| `store_fuse_start` | 1386 |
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
| `chromeBrowserPssKb` | {'int': 6232} |
| `chromeGpuPssKb` | {'int': 6232} |
| `chromeOtherPssKb` | {'int': 6232} |
| `chromeProcesses` | {'int': 6232} |
| `chromeProfiles` | {'int': 6232} |
| `chromeRendererMaxPssKb` | {'int': 6232} |
| `chromeRendererPssKb` | {'int': 6232} |
| `chromeRenderers` | {'int': 6232} |
| `chromeTabs` | {'int': 6232} |
| `chromeTabsProbedProfiles` | {'int': 6232} |
| `chromeUtilityPssKb` | {'int': 6232} |
| `desktopPssKb` | {'int': 6232} |
| `hostPssKb` | {'int': 6232} |
| `kind` | {'str': 6232} |
| `memAvailableKb` | {'int': 6232} |
| `memTotalKb` | {'int': 6232} |
| `otherPssKb` | {'int': 6232} |
| `processes` | {'int': 6232} |
| `pssFallbackProcesses` | {'int': 6232} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6232} |
| `boundedLogPssKb` | {'int': 6232} |
| `boxNodeOtherPssKb` | {'int': 6232} |
| `cookiePersistPssKb` | {'int': 6232} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6232} |
| `execDaemonWindowProcesses` | {'int': 6232} |
| `execDaemonWindowPssKb` | {'int': 6232} |
| `kind` | {'str': 6232} |
| `playwrightServerPssKb` | {'int': 6232} |
| `playwrightWorkerPssKb` | {'int': 6232} |
| `sandHostPssKb` | {'int': 6232} |
| `sessionSyncPssKb` | {'int': 6232} |
| `supervisorPssKb` | {'int': 6232} |
| `uaGovernorPssKb` | {'int': 6232} |
| `unrecognizedNodeProcesses` | {'int': 6232} |
| `unrecognizedNodePssKb` | {'int': 6232} |
| `webBotAuthPssKb` | {'int': 6232} |
| `windowRouterPssKb` | {'int': 6232} |
| `xfcePanelPssKb` | {'int': 6232} |
| `xvfbPssKb` | {'int': 6232} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1386} |
| `kind` | {'str': 1386} |
| `source` | {'str': 1386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6232 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
