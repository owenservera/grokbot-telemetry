# sandbox_telemetry_parse — 2026-12-19 01:25:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6330597 lines=13738
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6175 |
| `process_role_sample` | 6175 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6175} |
| `chromeGpuPssKb` | {'int': 6175} |
| `chromeOtherPssKb` | {'int': 6175} |
| `chromeProcesses` | {'int': 6175} |
| `chromeProfiles` | {'int': 6175} |
| `chromeRendererMaxPssKb` | {'int': 6175} |
| `chromeRendererPssKb` | {'int': 6175} |
| `chromeRenderers` | {'int': 6175} |
| `chromeTabs` | {'int': 6175} |
| `chromeTabsProbedProfiles` | {'int': 6175} |
| `chromeUtilityPssKb` | {'int': 6175} |
| `desktopPssKb` | {'int': 6175} |
| `hostPssKb` | {'int': 6175} |
| `kind` | {'str': 6175} |
| `memAvailableKb` | {'int': 6175} |
| `memTotalKb` | {'int': 6175} |
| `otherPssKb` | {'int': 6175} |
| `processes` | {'int': 6175} |
| `pssFallbackProcesses` | {'int': 6175} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6175} |
| `boundedLogPssKb` | {'int': 6175} |
| `boxNodeOtherPssKb` | {'int': 6175} |
| `cookiePersistPssKb` | {'int': 6175} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6175} |
| `execDaemonWindowProcesses` | {'int': 6175} |
| `execDaemonWindowPssKb` | {'int': 6175} |
| `kind` | {'str': 6175} |
| `playwrightServerPssKb` | {'int': 6175} |
| `playwrightWorkerPssKb` | {'int': 6175} |
| `sandHostPssKb` | {'int': 6175} |
| `sessionSyncPssKb` | {'int': 6175} |
| `supervisorPssKb` | {'int': 6175} |
| `uaGovernorPssKb` | {'int': 6175} |
| `unrecognizedNodeProcesses` | {'int': 6175} |
| `unrecognizedNodePssKb` | {'int': 6175} |
| `webBotAuthPssKb` | {'int': 6175} |
| `windowRouterPssKb` | {'int': 6175} |
| `xfcePanelPssKb` | {'int': 6175} |
| `xvfbPssKb` | {'int': 6175} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6175 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
