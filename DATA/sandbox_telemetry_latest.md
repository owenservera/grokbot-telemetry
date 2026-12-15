# sandbox_telemetry_parse — 2026-12-15 04:12:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2228357 lines=4896
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2175 |
| `process_role_sample` | 2175 |
| `store_fuse_start` | 538 |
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
| `chromeBrowserPssKb` | {'int': 2175} |
| `chromeGpuPssKb` | {'int': 2175} |
| `chromeOtherPssKb` | {'int': 2175} |
| `chromeProcesses` | {'int': 2175} |
| `chromeProfiles` | {'int': 2175} |
| `chromeRendererMaxPssKb` | {'int': 2175} |
| `chromeRendererPssKb` | {'int': 2175} |
| `chromeRenderers` | {'int': 2175} |
| `chromeTabs` | {'int': 2175} |
| `chromeTabsProbedProfiles` | {'int': 2175} |
| `chromeUtilityPssKb` | {'int': 2175} |
| `desktopPssKb` | {'int': 2175} |
| `hostPssKb` | {'int': 2175} |
| `kind` | {'str': 2175} |
| `memAvailableKb` | {'int': 2175} |
| `memTotalKb` | {'int': 2175} |
| `otherPssKb` | {'int': 2175} |
| `processes` | {'int': 2175} |
| `pssFallbackProcesses` | {'int': 2175} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2175} |
| `boundedLogPssKb` | {'int': 2175} |
| `boxNodeOtherPssKb` | {'int': 2175} |
| `cookiePersistPssKb` | {'int': 2175} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2175} |
| `execDaemonWindowProcesses` | {'int': 2175} |
| `execDaemonWindowPssKb` | {'int': 2175} |
| `kind` | {'str': 2175} |
| `playwrightServerPssKb` | {'int': 2175} |
| `playwrightWorkerPssKb` | {'int': 2175} |
| `sandHostPssKb` | {'int': 2175} |
| `sessionSyncPssKb` | {'int': 2175} |
| `supervisorPssKb` | {'int': 2175} |
| `uaGovernorPssKb` | {'int': 2175} |
| `unrecognizedNodeProcesses` | {'int': 2175} |
| `unrecognizedNodePssKb` | {'int': 2175} |
| `webBotAuthPssKb` | {'int': 2175} |
| `windowRouterPssKb` | {'int': 2175} |
| `xfcePanelPssKb` | {'int': 2175} |
| `xvfbPssKb` | {'int': 2175} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 538} |
| `kind` | {'str': 538} |
| `source` | {'str': 538} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2175 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
