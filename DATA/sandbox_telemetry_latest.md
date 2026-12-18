# sandbox_telemetry_parse — 2026-12-18 22:51:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6222201 lines=13502
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6069 |
| `process_role_sample` | 6069 |
| `store_fuse_start` | 1354 |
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
| `chromeBrowserPssKb` | {'int': 6069} |
| `chromeGpuPssKb` | {'int': 6069} |
| `chromeOtherPssKb` | {'int': 6069} |
| `chromeProcesses` | {'int': 6069} |
| `chromeProfiles` | {'int': 6069} |
| `chromeRendererMaxPssKb` | {'int': 6069} |
| `chromeRendererPssKb` | {'int': 6069} |
| `chromeRenderers` | {'int': 6069} |
| `chromeTabs` | {'int': 6069} |
| `chromeTabsProbedProfiles` | {'int': 6069} |
| `chromeUtilityPssKb` | {'int': 6069} |
| `desktopPssKb` | {'int': 6069} |
| `hostPssKb` | {'int': 6069} |
| `kind` | {'str': 6069} |
| `memAvailableKb` | {'int': 6069} |
| `memTotalKb` | {'int': 6069} |
| `otherPssKb` | {'int': 6069} |
| `processes` | {'int': 6069} |
| `pssFallbackProcesses` | {'int': 6069} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6069} |
| `boundedLogPssKb` | {'int': 6069} |
| `boxNodeOtherPssKb` | {'int': 6069} |
| `cookiePersistPssKb` | {'int': 6069} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6069} |
| `execDaemonWindowProcesses` | {'int': 6069} |
| `execDaemonWindowPssKb` | {'int': 6069} |
| `kind` | {'str': 6069} |
| `playwrightServerPssKb` | {'int': 6069} |
| `playwrightWorkerPssKb` | {'int': 6069} |
| `sandHostPssKb` | {'int': 6069} |
| `sessionSyncPssKb` | {'int': 6069} |
| `supervisorPssKb` | {'int': 6069} |
| `uaGovernorPssKb` | {'int': 6069} |
| `unrecognizedNodeProcesses` | {'int': 6069} |
| `unrecognizedNodePssKb` | {'int': 6069} |
| `webBotAuthPssKb` | {'int': 6069} |
| `windowRouterPssKb` | {'int': 6069} |
| `xfcePanelPssKb` | {'int': 6069} |
| `xvfbPssKb` | {'int': 6069} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1354} |
| `kind` | {'str': 1354} |
| `source` | {'str': 1354} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6069 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
