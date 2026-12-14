# sandbox_telemetry_parse — 2026-12-14 17:08:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1764162 lines=3891
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1723 |
| `process_role_sample` | 1723 |
| `store_fuse_start` | 437 |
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
| `chromeBrowserPssKb` | {'int': 1723} |
| `chromeGpuPssKb` | {'int': 1723} |
| `chromeOtherPssKb` | {'int': 1723} |
| `chromeProcesses` | {'int': 1723} |
| `chromeProfiles` | {'int': 1723} |
| `chromeRendererMaxPssKb` | {'int': 1723} |
| `chromeRendererPssKb` | {'int': 1723} |
| `chromeRenderers` | {'int': 1723} |
| `chromeTabs` | {'int': 1723} |
| `chromeTabsProbedProfiles` | {'int': 1723} |
| `chromeUtilityPssKb` | {'int': 1723} |
| `desktopPssKb` | {'int': 1723} |
| `hostPssKb` | {'int': 1723} |
| `kind` | {'str': 1723} |
| `memAvailableKb` | {'int': 1723} |
| `memTotalKb` | {'int': 1723} |
| `otherPssKb` | {'int': 1723} |
| `processes` | {'int': 1723} |
| `pssFallbackProcesses` | {'int': 1723} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1723} |
| `boundedLogPssKb` | {'int': 1723} |
| `boxNodeOtherPssKb` | {'int': 1723} |
| `cookiePersistPssKb` | {'int': 1723} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1723} |
| `execDaemonWindowProcesses` | {'int': 1723} |
| `execDaemonWindowPssKb` | {'int': 1723} |
| `kind` | {'str': 1723} |
| `playwrightServerPssKb` | {'int': 1723} |
| `playwrightWorkerPssKb` | {'int': 1723} |
| `sandHostPssKb` | {'int': 1723} |
| `sessionSyncPssKb` | {'int': 1723} |
| `supervisorPssKb` | {'int': 1723} |
| `uaGovernorPssKb` | {'int': 1723} |
| `unrecognizedNodeProcesses` | {'int': 1723} |
| `unrecognizedNodePssKb` | {'int': 1723} |
| `webBotAuthPssKb` | {'int': 1723} |
| `windowRouterPssKb` | {'int': 1723} |
| `xfcePanelPssKb` | {'int': 1723} |
| `xvfbPssKb` | {'int': 1723} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 437} |
| `kind` | {'str': 437} |
| `source` | {'str': 437} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1723 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
