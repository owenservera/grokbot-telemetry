# sandbox_telemetry_parse — 2026-12-22 18:11:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7786954 lines=16892
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7597 |
| `process_role_sample` | 7597 |
| `store_fuse_start` | 1686 |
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
| `chromeBrowserPssKb` | {'int': 7597} |
| `chromeGpuPssKb` | {'int': 7597} |
| `chromeOtherPssKb` | {'int': 7597} |
| `chromeProcesses` | {'int': 7597} |
| `chromeProfiles` | {'int': 7597} |
| `chromeRendererMaxPssKb` | {'int': 7597} |
| `chromeRendererPssKb` | {'int': 7597} |
| `chromeRenderers` | {'int': 7597} |
| `chromeTabs` | {'int': 7597} |
| `chromeTabsProbedProfiles` | {'int': 7597} |
| `chromeUtilityPssKb` | {'int': 7597} |
| `desktopPssKb` | {'int': 7597} |
| `hostPssKb` | {'int': 7597} |
| `kind` | {'str': 7597} |
| `memAvailableKb` | {'int': 7597} |
| `memTotalKb` | {'int': 7597} |
| `otherPssKb` | {'int': 7597} |
| `processes` | {'int': 7597} |
| `pssFallbackProcesses` | {'int': 7597} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7597} |
| `boundedLogPssKb` | {'int': 7597} |
| `boxNodeOtherPssKb` | {'int': 7597} |
| `cookiePersistPssKb` | {'int': 7597} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7597} |
| `execDaemonWindowProcesses` | {'int': 7597} |
| `execDaemonWindowPssKb` | {'int': 7597} |
| `kind` | {'str': 7597} |
| `playwrightServerPssKb` | {'int': 7597} |
| `playwrightWorkerPssKb` | {'int': 7597} |
| `sandHostPssKb` | {'int': 7597} |
| `sessionSyncPssKb` | {'int': 7597} |
| `supervisorPssKb` | {'int': 7597} |
| `uaGovernorPssKb` | {'int': 7597} |
| `unrecognizedNodeProcesses` | {'int': 7597} |
| `unrecognizedNodePssKb` | {'int': 7597} |
| `webBotAuthPssKb` | {'int': 7597} |
| `windowRouterPssKb` | {'int': 7597} |
| `xfcePanelPssKb` | {'int': 7597} |
| `xvfbPssKb` | {'int': 7597} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1686} |
| `kind` | {'str': 1686} |
| `source` | {'str': 1686} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7597 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
