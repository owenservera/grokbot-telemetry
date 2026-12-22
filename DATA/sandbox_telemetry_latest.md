# sandbox_telemetry_parse — 2026-12-22 06:40:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7327753 lines=15890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7151 |
| `process_role_sample` | 7151 |
| `store_fuse_start` | 1576 |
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
| `chromeBrowserPssKb` | {'int': 7151} |
| `chromeGpuPssKb` | {'int': 7151} |
| `chromeOtherPssKb` | {'int': 7151} |
| `chromeProcesses` | {'int': 7151} |
| `chromeProfiles` | {'int': 7151} |
| `chromeRendererMaxPssKb` | {'int': 7151} |
| `chromeRendererPssKb` | {'int': 7151} |
| `chromeRenderers` | {'int': 7151} |
| `chromeTabs` | {'int': 7151} |
| `chromeTabsProbedProfiles` | {'int': 7151} |
| `chromeUtilityPssKb` | {'int': 7151} |
| `desktopPssKb` | {'int': 7151} |
| `hostPssKb` | {'int': 7151} |
| `kind` | {'str': 7151} |
| `memAvailableKb` | {'int': 7151} |
| `memTotalKb` | {'int': 7151} |
| `otherPssKb` | {'int': 7151} |
| `processes` | {'int': 7151} |
| `pssFallbackProcesses` | {'int': 7151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7151} |
| `boundedLogPssKb` | {'int': 7151} |
| `boxNodeOtherPssKb` | {'int': 7151} |
| `cookiePersistPssKb` | {'int': 7151} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7151} |
| `execDaemonWindowProcesses` | {'int': 7151} |
| `execDaemonWindowPssKb` | {'int': 7151} |
| `kind` | {'str': 7151} |
| `playwrightServerPssKb` | {'int': 7151} |
| `playwrightWorkerPssKb` | {'int': 7151} |
| `sandHostPssKb` | {'int': 7151} |
| `sessionSyncPssKb` | {'int': 7151} |
| `supervisorPssKb` | {'int': 7151} |
| `uaGovernorPssKb` | {'int': 7151} |
| `unrecognizedNodeProcesses` | {'int': 7151} |
| `unrecognizedNodePssKb` | {'int': 7151} |
| `webBotAuthPssKb` | {'int': 7151} |
| `windowRouterPssKb` | {'int': 7151} |
| `xfcePanelPssKb` | {'int': 7151} |
| `xvfbPssKb` | {'int': 7151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1576} |
| `kind` | {'str': 1576} |
| `source` | {'str': 1576} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
