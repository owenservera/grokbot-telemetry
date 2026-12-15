# sandbox_telemetry_parse — 2026-12-15 05:57:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2309467 lines=5071
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2254 |
| `process_role_sample` | 2254 |
| `store_fuse_start` | 555 |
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
| `chromeBrowserPssKb` | {'int': 2254} |
| `chromeGpuPssKb` | {'int': 2254} |
| `chromeOtherPssKb` | {'int': 2254} |
| `chromeProcesses` | {'int': 2254} |
| `chromeProfiles` | {'int': 2254} |
| `chromeRendererMaxPssKb` | {'int': 2254} |
| `chromeRendererPssKb` | {'int': 2254} |
| `chromeRenderers` | {'int': 2254} |
| `chromeTabs` | {'int': 2254} |
| `chromeTabsProbedProfiles` | {'int': 2254} |
| `chromeUtilityPssKb` | {'int': 2254} |
| `desktopPssKb` | {'int': 2254} |
| `hostPssKb` | {'int': 2254} |
| `kind` | {'str': 2254} |
| `memAvailableKb` | {'int': 2254} |
| `memTotalKb` | {'int': 2254} |
| `otherPssKb` | {'int': 2254} |
| `processes` | {'int': 2254} |
| `pssFallbackProcesses` | {'int': 2254} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2254} |
| `boundedLogPssKb` | {'int': 2254} |
| `boxNodeOtherPssKb` | {'int': 2254} |
| `cookiePersistPssKb` | {'int': 2254} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2254} |
| `execDaemonWindowProcesses` | {'int': 2254} |
| `execDaemonWindowPssKb` | {'int': 2254} |
| `kind` | {'str': 2254} |
| `playwrightServerPssKb` | {'int': 2254} |
| `playwrightWorkerPssKb` | {'int': 2254} |
| `sandHostPssKb` | {'int': 2254} |
| `sessionSyncPssKb` | {'int': 2254} |
| `supervisorPssKb` | {'int': 2254} |
| `uaGovernorPssKb` | {'int': 2254} |
| `unrecognizedNodeProcesses` | {'int': 2254} |
| `unrecognizedNodePssKb` | {'int': 2254} |
| `webBotAuthPssKb` | {'int': 2254} |
| `windowRouterPssKb` | {'int': 2254} |
| `xfcePanelPssKb` | {'int': 2254} |
| `xvfbPssKb` | {'int': 2254} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 555} |
| `kind` | {'str': 555} |
| `source` | {'str': 555} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2254 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
