# sandbox_telemetry_parse — 2026-12-15 05:58:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2310477 lines=5073
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2255 |
| `process_role_sample` | 2255 |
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
| `chromeBrowserPssKb` | {'int': 2255} |
| `chromeGpuPssKb` | {'int': 2255} |
| `chromeOtherPssKb` | {'int': 2255} |
| `chromeProcesses` | {'int': 2255} |
| `chromeProfiles` | {'int': 2255} |
| `chromeRendererMaxPssKb` | {'int': 2255} |
| `chromeRendererPssKb` | {'int': 2255} |
| `chromeRenderers` | {'int': 2255} |
| `chromeTabs` | {'int': 2255} |
| `chromeTabsProbedProfiles` | {'int': 2255} |
| `chromeUtilityPssKb` | {'int': 2255} |
| `desktopPssKb` | {'int': 2255} |
| `hostPssKb` | {'int': 2255} |
| `kind` | {'str': 2255} |
| `memAvailableKb` | {'int': 2255} |
| `memTotalKb` | {'int': 2255} |
| `otherPssKb` | {'int': 2255} |
| `processes` | {'int': 2255} |
| `pssFallbackProcesses` | {'int': 2255} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2255} |
| `boundedLogPssKb` | {'int': 2255} |
| `boxNodeOtherPssKb` | {'int': 2255} |
| `cookiePersistPssKb` | {'int': 2255} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2255} |
| `execDaemonWindowProcesses` | {'int': 2255} |
| `execDaemonWindowPssKb` | {'int': 2255} |
| `kind` | {'str': 2255} |
| `playwrightServerPssKb` | {'int': 2255} |
| `playwrightWorkerPssKb` | {'int': 2255} |
| `sandHostPssKb` | {'int': 2255} |
| `sessionSyncPssKb` | {'int': 2255} |
| `supervisorPssKb` | {'int': 2255} |
| `uaGovernorPssKb` | {'int': 2255} |
| `unrecognizedNodeProcesses` | {'int': 2255} |
| `unrecognizedNodePssKb` | {'int': 2255} |
| `webBotAuthPssKb` | {'int': 2255} |
| `windowRouterPssKb` | {'int': 2255} |
| `xfcePanelPssKb` | {'int': 2255} |
| `xvfbPssKb` | {'int': 2255} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 555} |
| `kind` | {'str': 555} |
| `source` | {'str': 555} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2255 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
