# sandbox_telemetry_parse — 2026-12-15 23:40:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3080379 lines=6743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3004 |
| `process_role_sample` | 3004 |
| `store_fuse_start` | 725 |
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
| `chromeBrowserPssKb` | {'int': 3004} |
| `chromeGpuPssKb` | {'int': 3004} |
| `chromeOtherPssKb` | {'int': 3004} |
| `chromeProcesses` | {'int': 3004} |
| `chromeProfiles` | {'int': 3004} |
| `chromeRendererMaxPssKb` | {'int': 3004} |
| `chromeRendererPssKb` | {'int': 3004} |
| `chromeRenderers` | {'int': 3004} |
| `chromeTabs` | {'int': 3004} |
| `chromeTabsProbedProfiles` | {'int': 3004} |
| `chromeUtilityPssKb` | {'int': 3004} |
| `desktopPssKb` | {'int': 3004} |
| `hostPssKb` | {'int': 3004} |
| `kind` | {'str': 3004} |
| `memAvailableKb` | {'int': 3004} |
| `memTotalKb` | {'int': 3004} |
| `otherPssKb` | {'int': 3004} |
| `processes` | {'int': 3004} |
| `pssFallbackProcesses` | {'int': 3004} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3004} |
| `boundedLogPssKb` | {'int': 3004} |
| `boxNodeOtherPssKb` | {'int': 3004} |
| `cookiePersistPssKb` | {'int': 3004} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3004} |
| `execDaemonWindowProcesses` | {'int': 3004} |
| `execDaemonWindowPssKb` | {'int': 3004} |
| `kind` | {'str': 3004} |
| `playwrightServerPssKb` | {'int': 3004} |
| `playwrightWorkerPssKb` | {'int': 3004} |
| `sandHostPssKb` | {'int': 3004} |
| `sessionSyncPssKb` | {'int': 3004} |
| `supervisorPssKb` | {'int': 3004} |
| `uaGovernorPssKb` | {'int': 3004} |
| `unrecognizedNodeProcesses` | {'int': 3004} |
| `unrecognizedNodePssKb` | {'int': 3004} |
| `webBotAuthPssKb` | {'int': 3004} |
| `windowRouterPssKb` | {'int': 3004} |
| `xfcePanelPssKb` | {'int': 3004} |
| `xvfbPssKb` | {'int': 3004} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 725} |
| `kind` | {'str': 725} |
| `source` | {'str': 725} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3004 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
