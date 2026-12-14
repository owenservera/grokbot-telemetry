# sandbox_telemetry_parse — 2026-12-15 00:13:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2053997 lines=4521
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2005 |
| `process_role_sample` | 2005 |
| `store_fuse_start` | 503 |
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
| `chromeBrowserPssKb` | {'int': 2005} |
| `chromeGpuPssKb` | {'int': 2005} |
| `chromeOtherPssKb` | {'int': 2005} |
| `chromeProcesses` | {'int': 2005} |
| `chromeProfiles` | {'int': 2005} |
| `chromeRendererMaxPssKb` | {'int': 2005} |
| `chromeRendererPssKb` | {'int': 2005} |
| `chromeRenderers` | {'int': 2005} |
| `chromeTabs` | {'int': 2005} |
| `chromeTabsProbedProfiles` | {'int': 2005} |
| `chromeUtilityPssKb` | {'int': 2005} |
| `desktopPssKb` | {'int': 2005} |
| `hostPssKb` | {'int': 2005} |
| `kind` | {'str': 2005} |
| `memAvailableKb` | {'int': 2005} |
| `memTotalKb` | {'int': 2005} |
| `otherPssKb` | {'int': 2005} |
| `processes` | {'int': 2005} |
| `pssFallbackProcesses` | {'int': 2005} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2005} |
| `boundedLogPssKb` | {'int': 2005} |
| `boxNodeOtherPssKb` | {'int': 2005} |
| `cookiePersistPssKb` | {'int': 2005} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2005} |
| `execDaemonWindowProcesses` | {'int': 2005} |
| `execDaemonWindowPssKb` | {'int': 2005} |
| `kind` | {'str': 2005} |
| `playwrightServerPssKb` | {'int': 2005} |
| `playwrightWorkerPssKb` | {'int': 2005} |
| `sandHostPssKb` | {'int': 2005} |
| `sessionSyncPssKb` | {'int': 2005} |
| `supervisorPssKb` | {'int': 2005} |
| `uaGovernorPssKb` | {'int': 2005} |
| `unrecognizedNodeProcesses` | {'int': 2005} |
| `unrecognizedNodePssKb` | {'int': 2005} |
| `webBotAuthPssKb` | {'int': 2005} |
| `windowRouterPssKb` | {'int': 2005} |
| `xfcePanelPssKb` | {'int': 2005} |
| `xvfbPssKb` | {'int': 2005} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 503} |
| `kind` | {'str': 503} |
| `source` | {'str': 503} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2005 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
