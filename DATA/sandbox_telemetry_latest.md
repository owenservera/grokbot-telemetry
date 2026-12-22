# sandbox_telemetry_parse — 2026-12-22 11:37:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7517470 lines=16307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7335 |
| `process_role_sample` | 7335 |
| `store_fuse_start` | 1625 |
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
| `chromeBrowserPssKb` | {'int': 7335} |
| `chromeGpuPssKb` | {'int': 7335} |
| `chromeOtherPssKb` | {'int': 7335} |
| `chromeProcesses` | {'int': 7335} |
| `chromeProfiles` | {'int': 7335} |
| `chromeRendererMaxPssKb` | {'int': 7335} |
| `chromeRendererPssKb` | {'int': 7335} |
| `chromeRenderers` | {'int': 7335} |
| `chromeTabs` | {'int': 7335} |
| `chromeTabsProbedProfiles` | {'int': 7335} |
| `chromeUtilityPssKb` | {'int': 7335} |
| `desktopPssKb` | {'int': 7335} |
| `hostPssKb` | {'int': 7335} |
| `kind` | {'str': 7335} |
| `memAvailableKb` | {'int': 7335} |
| `memTotalKb` | {'int': 7335} |
| `otherPssKb` | {'int': 7335} |
| `processes` | {'int': 7335} |
| `pssFallbackProcesses` | {'int': 7335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7335} |
| `boundedLogPssKb` | {'int': 7335} |
| `boxNodeOtherPssKb` | {'int': 7335} |
| `cookiePersistPssKb` | {'int': 7335} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7335} |
| `execDaemonWindowProcesses` | {'int': 7335} |
| `execDaemonWindowPssKb` | {'int': 7335} |
| `kind` | {'str': 7335} |
| `playwrightServerPssKb` | {'int': 7335} |
| `playwrightWorkerPssKb` | {'int': 7335} |
| `sandHostPssKb` | {'int': 7335} |
| `sessionSyncPssKb` | {'int': 7335} |
| `supervisorPssKb` | {'int': 7335} |
| `uaGovernorPssKb` | {'int': 7335} |
| `unrecognizedNodeProcesses` | {'int': 7335} |
| `unrecognizedNodePssKb` | {'int': 7335} |
| `webBotAuthPssKb` | {'int': 7335} |
| `windowRouterPssKb` | {'int': 7335} |
| `xfcePanelPssKb` | {'int': 7335} |
| `xvfbPssKb` | {'int': 7335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1625} |
| `kind` | {'str': 1625} |
| `source` | {'str': 1625} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
