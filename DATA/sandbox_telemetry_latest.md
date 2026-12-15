# sandbox_telemetry_parse — 2026-12-15 02:22:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2157309 lines=4740
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2106 |
| `process_role_sample` | 2106 |
| `store_fuse_start` | 520 |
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
| `chromeBrowserPssKb` | {'int': 2106} |
| `chromeGpuPssKb` | {'int': 2106} |
| `chromeOtherPssKb` | {'int': 2106} |
| `chromeProcesses` | {'int': 2106} |
| `chromeProfiles` | {'int': 2106} |
| `chromeRendererMaxPssKb` | {'int': 2106} |
| `chromeRendererPssKb` | {'int': 2106} |
| `chromeRenderers` | {'int': 2106} |
| `chromeTabs` | {'int': 2106} |
| `chromeTabsProbedProfiles` | {'int': 2106} |
| `chromeUtilityPssKb` | {'int': 2106} |
| `desktopPssKb` | {'int': 2106} |
| `hostPssKb` | {'int': 2106} |
| `kind` | {'str': 2106} |
| `memAvailableKb` | {'int': 2106} |
| `memTotalKb` | {'int': 2106} |
| `otherPssKb` | {'int': 2106} |
| `processes` | {'int': 2106} |
| `pssFallbackProcesses` | {'int': 2106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2106} |
| `boundedLogPssKb` | {'int': 2106} |
| `boxNodeOtherPssKb` | {'int': 2106} |
| `cookiePersistPssKb` | {'int': 2106} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2106} |
| `execDaemonWindowProcesses` | {'int': 2106} |
| `execDaemonWindowPssKb` | {'int': 2106} |
| `kind` | {'str': 2106} |
| `playwrightServerPssKb` | {'int': 2106} |
| `playwrightWorkerPssKb` | {'int': 2106} |
| `sandHostPssKb` | {'int': 2106} |
| `sessionSyncPssKb` | {'int': 2106} |
| `supervisorPssKb` | {'int': 2106} |
| `uaGovernorPssKb` | {'int': 2106} |
| `unrecognizedNodeProcesses` | {'int': 2106} |
| `unrecognizedNodePssKb` | {'int': 2106} |
| `webBotAuthPssKb` | {'int': 2106} |
| `windowRouterPssKb` | {'int': 2106} |
| `xfcePanelPssKb` | {'int': 2106} |
| `xvfbPssKb` | {'int': 2106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 520} |
| `kind` | {'str': 520} |
| `source` | {'str': 520} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
