# sandbox_telemetry_parse — 2026-12-18 09:39:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5680559 lines=12319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5540 |
| `process_role_sample` | 5540 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5540} |
| `chromeGpuPssKb` | {'int': 5540} |
| `chromeOtherPssKb` | {'int': 5540} |
| `chromeProcesses` | {'int': 5540} |
| `chromeProfiles` | {'int': 5540} |
| `chromeRendererMaxPssKb` | {'int': 5540} |
| `chromeRendererPssKb` | {'int': 5540} |
| `chromeRenderers` | {'int': 5540} |
| `chromeTabs` | {'int': 5540} |
| `chromeTabsProbedProfiles` | {'int': 5540} |
| `chromeUtilityPssKb` | {'int': 5540} |
| `desktopPssKb` | {'int': 5540} |
| `hostPssKb` | {'int': 5540} |
| `kind` | {'str': 5540} |
| `memAvailableKb` | {'int': 5540} |
| `memTotalKb` | {'int': 5540} |
| `otherPssKb` | {'int': 5540} |
| `processes` | {'int': 5540} |
| `pssFallbackProcesses` | {'int': 5540} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5540} |
| `boundedLogPssKb` | {'int': 5540} |
| `boxNodeOtherPssKb` | {'int': 5540} |
| `cookiePersistPssKb` | {'int': 5540} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5540} |
| `execDaemonWindowProcesses` | {'int': 5540} |
| `execDaemonWindowPssKb` | {'int': 5540} |
| `kind` | {'str': 5540} |
| `playwrightServerPssKb` | {'int': 5540} |
| `playwrightWorkerPssKb` | {'int': 5540} |
| `sandHostPssKb` | {'int': 5540} |
| `sessionSyncPssKb` | {'int': 5540} |
| `supervisorPssKb` | {'int': 5540} |
| `uaGovernorPssKb` | {'int': 5540} |
| `unrecognizedNodeProcesses` | {'int': 5540} |
| `unrecognizedNodePssKb` | {'int': 5540} |
| `webBotAuthPssKb` | {'int': 5540} |
| `windowRouterPssKb` | {'int': 5540} |
| `xfcePanelPssKb` | {'int': 5540} |
| `xvfbPssKb` | {'int': 5540} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5540 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
