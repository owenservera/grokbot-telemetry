# sandbox_telemetry_parse — 2026-12-18 02:31:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5360255 lines=11631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5226 |
| `process_role_sample` | 5226 |
| `store_fuse_start` | 1169 |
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
| `chromeBrowserPssKb` | {'int': 5226} |
| `chromeGpuPssKb` | {'int': 5226} |
| `chromeOtherPssKb` | {'int': 5226} |
| `chromeProcesses` | {'int': 5226} |
| `chromeProfiles` | {'int': 5226} |
| `chromeRendererMaxPssKb` | {'int': 5226} |
| `chromeRendererPssKb` | {'int': 5226} |
| `chromeRenderers` | {'int': 5226} |
| `chromeTabs` | {'int': 5226} |
| `chromeTabsProbedProfiles` | {'int': 5226} |
| `chromeUtilityPssKb` | {'int': 5226} |
| `desktopPssKb` | {'int': 5226} |
| `hostPssKb` | {'int': 5226} |
| `kind` | {'str': 5226} |
| `memAvailableKb` | {'int': 5226} |
| `memTotalKb` | {'int': 5226} |
| `otherPssKb` | {'int': 5226} |
| `processes` | {'int': 5226} |
| `pssFallbackProcesses` | {'int': 5226} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5226} |
| `boundedLogPssKb` | {'int': 5226} |
| `boxNodeOtherPssKb` | {'int': 5226} |
| `cookiePersistPssKb` | {'int': 5226} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5226} |
| `execDaemonWindowProcesses` | {'int': 5226} |
| `execDaemonWindowPssKb` | {'int': 5226} |
| `kind` | {'str': 5226} |
| `playwrightServerPssKb` | {'int': 5226} |
| `playwrightWorkerPssKb` | {'int': 5226} |
| `sandHostPssKb` | {'int': 5226} |
| `sessionSyncPssKb` | {'int': 5226} |
| `supervisorPssKb` | {'int': 5226} |
| `uaGovernorPssKb` | {'int': 5226} |
| `unrecognizedNodeProcesses` | {'int': 5226} |
| `unrecognizedNodePssKb` | {'int': 5226} |
| `webBotAuthPssKb` | {'int': 5226} |
| `windowRouterPssKb` | {'int': 5226} |
| `xfcePanelPssKb` | {'int': 5226} |
| `xvfbPssKb` | {'int': 5226} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1169} |
| `kind` | {'str': 1169} |
| `source` | {'str': 1169} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5226 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
